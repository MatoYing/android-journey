---
typora-copy-images-to: ../../assets
---

## Android 中的多进程模式

这里的多进程指单个应用内运行多个进程，而非不同应用之间的多进程。如何开启多进程？在 AndroidManifest.xml 中，通过 `android:process` 属性即可为四大组件（Activity、Service、Receiver、Provider）指定独立进程：

```xml
<!-- 主进程（没有指定process，运行在默认进程）：com.example.app -->
<activity android:name=".MainActivity" />

<!-- 私有进程：com.example.app:remote -->
<service android:name=".MusicService"
         android:process=":remote" />

<!-- 全局进程：com.example.another -->
<service android:name=".DownloadService"
         android:process="com.example.another" />
```

开启多进程后，系统会 `fork()` 出新的 Linux 进程，为每个进程分配独立的虚拟机实例，分配独立的内存地址空间。

首先，全局进程已经过时，当初设计这种不带 `:` 的全局进程名，目的是让 App A 和 App B 运行在同一个 Linux 进程里，共享内存数据。但在现代 Android 系统中，要实现跨 App 共享进程必须满足两个硬性前提，相同的签名和在 Manifest 根节点声明相同的 `android:sharedUserId`，后者已经被废弃（Android 的安全模型以 Linux UID 作为沙箱边界，实现数据、进程、资源和权限的隔离，而 sharedUserId 让多个应用共享同一个 UID，破坏了整个沙箱体系）。

而私有进程主要用在是“物理隔离”与“独立生命周期”，典型场景如下：

+ 崩溃隔离：将不可控的高危模块（WebView、Native 库）放到私有进程，崩溃只影响该进程，主进程不闪退。
+ 内存隔离：每个 Android 进程在系统底层都有一个严格的堆内存上限（通常 256MB ~ 512MB 左右），重度内存操作（长图渲染、视频转码）放到私有进程，会拥有独立 Heap 上限，即使 OOM 也不影响主进程，任务完成后可彻底释放内存。
+ 生命周期独立：轻量常驻服务（推送、长连接）放到私有进程，启动开销低、内存占用小，唤醒成本低，不拖累主进程。
+ 彻底资源释放：任务完成后直接 `System.exit(0)` 杀死私有进程，操作系统内核回收全部资源，解决难以解决的内存泄漏（比如第三方 SDK 内部单例无法释放）。

两个进程基于同一个应用怎么区分呢？

```java
public class MyApp extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        
        // 获取当前进程名
        String processName = getProcessName();
        
        if (processName.equals(getPackageName())) {
            // 主进程：初始化UI相关
            initImageLoader();
            initNetwork();
        } else if (processName.equals(getPackageName() + ":remote")) {
            // Remote进程：只初始化音乐播放相关
            initMusicEngine();
        }
    }
}
```

之后这两个进程进程进行通信，就需要用到 IPC 机制。

另外需要注意，多进程会造成很多问题，比如下面几个：

1）静态成员和单例模式完全失效

- 如果你在 A 进程修改了一个静态变量 Config.isDebug = true，在 B 进程中读取这个变量，它依然是初始值（比如 false）。
- 单例模式本质上也是基于静态变量。A 进程一个单例对象，B 进程一个单例对象，它们不是同一个实例，无法通过单例来共享数据。

这是因为 Android 的每一个进程都会被分配一个独立的虚拟机（VM），每个虚拟机都有自己独立的内存地址空间。

2）线程同步机制完全失效

+ 如果你在 A 进程对某个方法加了锁，B 进程依然可以同时访问这个方法（因为它是两个不同的虚拟机实例在跑）。

所有的同步锁（如 synchronized 关键字、ReentrantLock 等）都是基于 JVM 内部的对象锁或内存屏障，用范围仅限于当前的虚拟机（即当前进程）。

3）SharedPreferences 的可靠性下降

+ 如果 A 进程和 B 进程同时修改同一个 SP 文件，会导致数据覆盖或丢失。由于它不支持进程间同步，读到的数据也可能是旧的缓存数据。

4）Application 会多次创建

当一个组件运行在新的进程中时，系统需要为该进程启动一个新的虚拟机。启动虚拟机的过程包括：

1. 加载进程。
2. 创建该进程对应的 Application 实例。
3. 调用 Application.onCreate()。

所以一定要进行额外处理，如果不处理，会导致重复初始化（如 SDK、数据库、日志等），可能会导致严重问题（之前 Settings 应用里为了杜比音效开了一个进程，导致 Application 初始话了两回，从而导致里面的 SomeIp 注册了两回，导致不能使用）。

## IPC 基础概念介绍

IPC（Inter-Process Communication）指的是进程间通信，即在两个相互隔离的进程之间进行数据交换的过程。

虽然 Android 基于 Linux 内核，但它并未完全沿用 Linux 传统的通信方式（如命名管道、消息队列等），而是构建了一套以 Binder 为核心的通信体系。Binder 以其高效、安全的特性，成为了 Android 系统中最具代表性的 IPC 方案。此外，Android 也支持 Socket，常用于跨网络或设备内两个相对独立的进程间通信。

### Serializable 接口

Serializable 是 Java 提供的一个标记接口（接口内没有方法）。它的作用是告诉 JVM：这个类的对象是可以被序列化的。

+ 序列化（Serialization）是指将内存中的对象（具体来说是，对象的状态，类型信息和字段值）转换为字节流的过程，以便能够将该对象保存到文件、数据库，或者进行网络传输。

+ 反序列化（Deserialization）就是将字节流转换回对象的过程，以便构建原始对象。

![image-20261022192558345](../../assets/image-20261022192558345.png)

在 Android 开发中，Serializable 主要用于以下三个地方：

+ Activity/Fragment 间的数据传递： 通过 Intent 或 Bundle 传递自定义对象。

  ```java
  Intent intent = new Intent(this, SecondActivity.class);
  User user = new User("Eric", 35);
  // user必须实现Serializable或Parcelable
  intent.putExtra("User", user);
  startActivity(intent);
  
  User user = (User) getIntent().getSerializableExtra("User");
  ```

+ 持久化存储：将对象保存到本地文件或数据库中。

+ 网络传输：可以用 Java 对象序列化的方式，但更流行的是 Json 序列化的方式。序列化方式不仅仅有 Java 对象序列化（Serializable），还有 Json 序列化、ProtoBuff 序列化等。

常规代码的实现：

1）实现 Serializable 接口。

```java
// Serializable是一个标记接口，没有任何方法，告诉JVM，该类的对象可以被序列化
public class Person implements Serializable {
    // 手动指定一个固定值，让系统不要自动计算，保证类的兼容
    private static final long serialVersionUID = 1L;
    private String name;
    private int age;

    // 省略构造方法、getters和setters
}
```

第二步，声明 ObjectOutputStream。

```java
// ObjectOutputStream：用于将对象转换为字节流，并写入到指定的输出流（如文件、网络流）中
// FileOutputStream：将数据写入到文件person.ser中，该文件保存序列化后的对象。
ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("person.ser"));
```

第三步，调用 ObjectOutputStream 的 writeObject 方法，将对象序列化并写入到输出流中。

```java
Person person = new Person("沉默王二", 18);
out.writeObject(person);
```

反序列化。反序列化出来的 newPerson 和原对象 Person内容一模一样，但它们在堆内存中的地址是不同的。

```java
ObjectInputStream in = new ObjectInputStream(new FileInputStream("person.ser"));
Person deserializedPerson = (Person) in.readObject();
System.out.println(deserializedPerson.getName()); // 输出: 沉默王二
System.out.println(deserializedPerson.getAge());  // 输出: 18
```

######  serialVersionUID

再说一下 `serialVersionUID` 的意义：

```java
public class User implements Serializable {
    private static final long serialVersionUID = 1L;
    
    private String name;
    private int age;
    private String email;  // 比如，新增字段
}
```

新增前：

```
User{name="张三", age=25}
serialVersionUID = 1L  ← 固定值
```

新增后：

```
serialVersionUID = 1L  ← 还是 1L，没变！
文件中的值: serialVersionUID = 1L  ← 匹配！
```

结果：

```java
User newUser = (User) in.readObject();
// name = "张三"  ✓
// age = 25      ✓
// email = null  ← 新字段为默认值，但程序没崩溃
```

如果不加：

```
系统重新计算：serialVersionUID = 9876543210L  ← 变了
文件中的值：serialVersionUID = 1234567890L  ← 旧版本
两者不匹配：InvalidClassException → 程序崩溃
```

这样做就是为了版本兼容（增删字段不影响），防止崩溃。

###### 为什么 int 不用序列化呢？

并不是 int 不用序列化，而是 int 本身就具备可序列化的属性，它是序列化过程中的最小原子单元，一个 int 在内存里永远固定占据 4 个字节（32位）。它的结构是透明的、标准的。JVM 根本不需要任何额外的“说明书”就可以直接把 int 转换成二进制。

###### 为啥不默认实现 Serializable 接口呢？多此一举？

+ 安全性：如果所有对象默认都是可序列化的，那么系统中的任何敏感信息（password）都可以轻而易举地被写到磁盘上或通过网络发送出去。通过让类实现 Serializable 接口，程序员实际上是在做一个显式声明：“我确认这个类的数据是可以被安全地导出并传输的。”
+ 技术可行性：并不是所有的 Java 对象都能被转换成字节流，比如 Thread、Socket 等（正常不会放在对象里）。
+ 性能：序列化涉及大量的反射（Reflection）操作，通过“按需开启”，降低性能影响。

### Parcelable 接口

Parcelable 是 Android 专属的序列化接口，专门用于在 Android 组件之间（如 Activity、Fragment、Service）高效传递对象。

当你在 Activity 之间传递数据或调用 AIDL 接口时，底层流程如下：

1. 用户态映射：进程 A 将对象通过 `writeToParcel()` 写入一块内存缓冲区。
2. 内核拷贝：Binder 驱动将这块数据从进程 A 的内核缓冲区拷贝（或映射）到进程 B 的内核缓冲区。
3. 还原对象：进程 B 调用 `CREATOR.createFromParcel`，根据二进制流重新“拼装”出一个新的对象实例。

```
用户态(进程A): User对象 -> writeToParcel() -> Parcel数据
                    ↓
内核态:          Binder驱动拷贝/映射
                    ↓
用户态(进程B): Parcel数据 -> CREATOR.createFromParcel() -> 新User对象
```

代码示例：

+ Parcelable：约定对象如何写入、如何重建
+ Parcel：存放扁平化数据的容器，支持基本类型、字符串、Parcelable 等。
+ CREATOR：对方进程从 Parcel 中读取数据，创建对象。

```java
public class User implements Parcelable {
    private String name;
    private int age;

    public User(String name, int age) {
        this.name = name;
        this.age = age;
    }


    // 反序列化构造函数，用于从Parcel中读取数据恢复出User对象
    // 顺序必须和写入时保持一致
    protected User(Parcel in) {
        name = in.readString();
        age = in.readInt();
    }

    // 将当前对象的字段写入到Parcel中
    // 写入顺序要与读取顺序一致，否则读取会出错或产生异常
    // flags由系统调用，自己不用不管
    @Override
    public void writeToParcel(@NonNull Parcel dest, int flags) {
        dest.writeString(name);
        dest.writeInt(age);
    }

    // 不太用，不用管，返回不同的值是为了处理文件描述符
    @Override
    public int describeContents() {
        return 0;
    }

    // CREATOR是系统用来构建Parcelable对象的工具
    public static final Creator<User> CREATOR = new Creator<User>() {
        // 从Parcel创建对象，调用上面的构造函数
        @Override
        public User createFromParcel(Parcel in) {
            return new User(in);
        }

        @Override
        public User[] newArray(int size) {
            return new User[size];
        }
    };
}
```

```java
Intent intent = new Intent(this, SecondActivity.class);
User user = new User("Eric", 35);
intent.putExtra("User", user);
startActivity(intent);
```

```java
User user = getIntent().getParcelableExtra("User");
```

在 Kotlin 中，实现 Parcelable 变得极其简单。只需要使用 `@Parcelize` 注解，编译器会自动帮你生成上述复杂的样板代码。

```kotlin
@Parcelize
class User(val name: String, val age: Int) : Parcelable
```

那么，Serializable 和 Parcelable 到底有什么区别？可以看它们的序列化与反序列化过程：

Serializable 序列化：

```
User 对象
  ↓
oos.writeObject(user)
  ↓
【反射获取类信息】提取全限定类名 "com.example.User" 与 serialVersionUID
  ↓
【反射扫描字段声明】提取字段清单与类型（字段名 "name"、"age" 及其数据类型）
  ↓
【写入元数据】把类名、版本号、字段清单完整打包写入 I/O 流
  ↓
【反射读取并写入字段值】
反射获取 name 值 ──> 转化为字节写入流
反射获取 age 值  ──> 转化为 4 字节写入流
  ↓
底层结果：包含完整类结构元数据 + 字段值的自描述 Java 字节流 (byte[])
```

Serializable 反序列化：

```
Java 字节流 (byte[])
  ↓
ois.readObject()
  ↓
【读取并校验元数据】解析流中的类名与 serialVersionUID，与本地 User.class 比对一致性
  ↓
【底层分配内存】JVM 绕过 User 构造函数，直接在内存开辟对象空间
  ↓
【反射填充字段数据】
从流中读取 name 字节 ──> 通过反射直接注入 user.name
从流中读取 age 字节  ──> 通过反射直接注入 user.age
  ↓
返回全新的 User 对象
```

Parcelable 序列化：

```
User 对象
  ↓
parcel.writeParcelable(user, 0)
  ↓
【系统写入元数据】JNI 写入当前类名全称："com.example.User"
  ↓
【开发者写入数据】回调 user.writeToParcel(dest, 0)
  ↓
JNI 写入：dest.writeString(name)  ──> Native 内存按 4 字节对齐追加字符字节
JNI 写入：dest.writeInt(age)       ──> Native 内存按 4 字节直接追加 32 位整型
  ↓
底层结果：C++ Native 缓冲区（连续无流式封装的裸二进制内存块）
```

Parcelable 反序列化：

```
目标进程接收到 Native Parcel 内存块
  ↓
parcel.readParcelable(classLoader)
  ↓
【读取类名】从 Parcel 中读取类名："com.example.User"
  ↓
【查找 CREATOR】通过 classLoader 加载类，反射获取静态成员 `CREATOR`（有系统缓存）
  ↓
【实例化】调用 CREATOR.createFromParcel(in)  ──> 开发者在此处显式 new User(in)
  ↓
【还原字段】
JNI 读取：in.readString()  ──> 从 Native 内存当前指针读取字符串
JNI 读取：in.readInt()     ──> 从 Native 内存当前指针读取 4 字节 int
  ↓
返回全新的 User 对象
```

| **维度**     | Serializable（I/O 流模型）                                   | Parcelable（内存缓冲区模型）                                 |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **底层形态** | 流式管道协议（Stream）                                       | 一块连续的裸内存（Buffer）                                   |
| **操作方式** | “打包发快递”： 必须经过一系列 Stream 管道类（`ObjectOutputStream` -> `ByteArrayOutputStream`），一层层包装协议头、魔数和元数据，中途不断生成临时的缓冲数组（`byte[]`）。 | “直接在黑板上填格子”： 底层就是一个 C++ 指针 `void* mData`。写数据就相当于 C 语言的内存直接赋值： `*(int*)(mData + offset) = 18; offset += 4;` 没有中间包装，没有多余流对象。 |
| **设计初衷** | 面向文件与网络： 数据可能断断续续到达，必须有流的协议头、断句标记和自描述信息，接收端才能知道怎么解析。 | 面向单机跨进程（IPC）： 目标就是把数据以最低开销填满一块内存，直接丢给内核 Binder 驱动拷贝，不需要任何协议封装。 |

+ Serializable：是带大量协议包装、走 I/O 管道层层转手的二进制字节流。会涉及反射，生成大量临时对象，加重 GC 负担。适用于持久化/网络。

+ Parcelable：是跳过所有中间管道，直接用指针往 Native 内存块里硬写的二进制裸数据。仅限 Android 运行时的组件间数据传递（包括进程内和进程间）。

###### flags

+ 0：参数传递，客户端 → 服务端（调用方法时传参）。
+ 1：返回值，服务端 → 客户端（方法执行后返回结果），比如可以立刻自毁 Native 资源，无需苦等 GC。

```
客户端（进程 A）                    服务端（进程 B）
      │                                │
      ├─ ① 调用方法 ─────────────────→│
      │   addUser(user)                │
      │   user 是【参数】              │
      │   flags = 0 ✅                 │
      │                                │
      │   ② 执行方法                   │
      │   User result = getUser()      │
      │                                │
      ├─ ③ 返回结果 ←─────────────────┤
      │   result 是【返回值】          │
      │   flags = 1 ✅                 │
```

```java
// AIDL 接口
interface IMyService {
    void addUser(in User user); // user 是参数
}
// 客户端调用
User user = new User("张三", 25);
myService.addUser(user);
// 系统内部：
// user.writeToParcel(parcel, 0) ← flags = 0（参数传递）



// AIDL 接口
interface IMyService {
    User getUser(); // User 是返回值
}
// 客户端调用
User result = myService.getUser();
// 系统内部（服务端）：
// User user = new User("李四", 30);
// reply.writeParcelable(user, 1) ← flags = 1（返回值）
// user.writeToParcel(reply, 1) ← 你的方法收到 flags = 1
```

###### describeContents()

`describeContents()` 是对象向系统报备是否持有文件描述符。返回 0 表示纯内存数据，返回 1 表示包含 FD（文件描述符），系统会通过内核机制在目标进程中创建合法的 FD 副本。（文件描述符（FD）是进程私有的资源索引，指向真实地址。同一个 FD 数字（如 3）在不同进程中指向完全不同的资源。直接传递 FD 数字，目标进程会误操作自己的同名索引，导致数据错乱或崩溃）

###### Parcelable 处理嵌套对象

```java
// 错误写法
protected User(Parcel in) {
    name = in.readString(); // String是系统类，没问题
    // 传入null，readParcelable会使用BootClassLoader
    book = in.readParcelable(null); 
}

// 正确写法
protected User(Parcel in) {
    name = in.readString();
    // 明确告诉Parcel，使用加载Book类的那个类加载器
    book = in.readParcelable(Book.class.getClassLoader());
}
```

这里会涉及类加载器的知识点，额外说一下。

在 Java/Android 中，每一个类都是由 ClassLoader 加载的。Android 中主要有两种常用的 ClassLoader：

+ BootClassLoader：负责加载 Android 系统框架层（Framework）的类（如 String、Integer、ArrayList 等）。
+ PathClassLoader：负责加载你自己的 App 里的类（如你写的 User、Book 等）。

Parcel 是 Android 系统库的类，它是由 BootClassLoader 加载的，你如果调用 `in.readParcelable(null)` 系统默认会使用 BootClassLoader 去尝试寻找类，这样就会找不到。

### mmap

###### 内存映射（mmap）

首先说一下它是什么：mmap（memory map）是 Linux 提供的一种内存映射机制，它将文件或设备映射到进程的虚拟地址空间，使得对文件的操作可以像操作内存一样通过指针读写来完成。

一般提到 mmap 我们都是指的磁盘文件系统的映射逻辑。传统读写需要内核态与用户态之间的数据拷贝，而 mmap 让用户空间直接访问内核页缓存中的页，省去了拷贝开销。

+ 传统 I/O 的 2 次拷贝：磁盘 $\rightarrow$ 内核缓冲区 $\rightarrow$ 用户缓冲区。
+ mmap I/O 的 1 次拷贝：数据从磁盘读到内核页缓存后，因为用户虚拟地址已经映射到这里了，进程可以直接读。数据不需要再从内核拷贝到用户空间。

mmap 分为两种：

+ 文件映射：它将虚拟内存连接到磁盘上的一个真实文件或内核设备文件。它调用时必须先 `open()` 一个文件，把它的 fd 传给 mmap。刚开始只分配虚拟地址。只有当你真正读取这段内存时，底层才会触发缺页异常（Page Fault），把磁盘文件内容加载到内核的页缓存（Page Cache）中。你对这段内存的改动，内核会在合适的时候异步刷回磁盘文件。
+ 匿名映射：这种形式的 mmap 背后没有对应的真实文件。它纯粹是为了向操作系统申请一块干净的、全零的物理内存。调用时传入的 fd 参数为 -1，并在标志位中指定 `MAP_ANONYMOUS`。它不涉及任何磁盘 I/O。当触发缺页中断时，内核直接在物理内存（RAM）里分一个干净的页面给它。

```c
// 获得文件描述符
int fd = open("/dev/binder", O_RDWR);
// 传入fd进行文件映射
void* mapped = mmap(NULL, 1016 * 1024, PROT_READ, MAP_PRIVATE, fd, 0);
```

另外还有一个核心标志位：

| 组合形式                        | 背后有无文件 | 修改是否影响文件/其他进程                                    | 典型核心用途                                                 |
| ------------------------------- | ------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **共享文件映射（MAP_SHARED）**  | 有           | 是（修改同步到磁盘，别人可见）                               | 传统的跨进程共享内存，用来高效传输大量文件数据。             |
| **私有文件映射（MAP_PRIVATE）** | 有           | 否（写时复制，把数据复制一份到该进程的独立私有内存里，不会同步回磁盘文件，其他进程看不到你的修改） | 加载动态链接库（`.so` 文件），多个 App 共享同一个 `.so` 文件的代码段，但各自的全局变量互不干扰。 |
| **共享匿名映射（MAP_SHARED）**  | 无           | 是（无文件，但父子进程间数据共享）                           | 因为没有文件 FD，它通常只能用于父子进程之间（父进程 `mmap` 后 `fork()` 出子进程，子进程天然继承父进程的 VMA 映射表） |
| **私有匿名映射（MAP_PRIVATE）** | 无           | 否（完全独立的纯内存空间）                                   | 常规的内存分配，如 `malloc` 申请大内存，或者进程的堆、栈区域 |

###### binder_mmap

上面介绍完了常说的磁盘文件系统的 mmap，下面介绍 binder_mmap。

首先 Linux 也有多态的概念，为特定的文件描述符（fd）提供了“专属实现”。在 Linux 内核里，mmap 系统调用其实是一个空壳子，整个过程其实是这样的：

+ 用户态：进程调用标准库的 mmap。

+ 系统调用层：VFS（Virtual File System，虚拟文件系统，它的工作就是根据 fd 找到对应的驱动）接收到请求。

  + 场景 A：`open("/text")`，VFS 发现 `/text` 位于磁盘分区上，由 ext4 驱动管辖。VFS 为这个 fd 关联了 ext4_file_operations。当你调 mmap 时，内核执行的是 ext4_file_mmap。

  + 场景 B：`open("/dev/binder")`，VFS 发现 `/dev/binder` 是一个字符设备，由 binder 驱动管辖。VFS 为这个 fd 关联了 binder_fops。当你调 mmap 时，内核执行的是 binder_mmap。

    ![image-20261022192633522](../../assets/image-20261022192633522.png)

+ 识别设备：内核查看你传入的 binder_fd（文件描述符），发现它指向的是 `/dev/binder` 这个字符设备。

+ 分发请求：内核查找到 Binder 驱动注册的 file_operations 结构体。

  ```c
  // 在Linux内核开发中，每个驱动程序都会定义一张“功能清单”。
  // 对于Binder驱动来说，它的清单大概长这样：
  static const struct file_operations binder_fops = {
      .owner = THIS_MODULE,
      .open = binder_open,     // 当你open("/dev/binder")时执行这个
      .mmap = binder_mmap,     // 当你对binder_fd执行mmap时执行这个
      .unlocked_ioctl = binder_ioctl, // 当你执行ioctl时执行这个
      // ... 其他操作
  };
  ```

+ 执行实现：内核发现 Binder 驱动在这个结构体里注册了 `.mmap = binder_mmap`，于是就跳转到 Binder 驱动内部执行 binder_mmap 函数。

###### 什么是驱动？

上面提到的 `/dev/binder` 就是一个驱动程序（准确地说是驱动程序在用户空间的一个“入口”）。驱动程序（Device Driver）是连接操作系统内核与设备之间的“翻译官”。它的作用是，对于硬件（如硬盘、显卡、键盘）只懂电信号和寄存器指令；对于应用程序（如微信、游戏）只懂高级语言指令，驱动就是负责把应用程序的请求转换成硬件能懂的操作，反之亦然。比如 `/dev/tty` 串口、`/dev/fb0` 显卡。

通常驱动是为了操控硬件，但 Binder 是一个“虚拟设备驱动”，它没有对应的实体硬件。Android 把它写成驱动，主要是为了合法”进入内核空间（驱动程序运行在系统的内核空间，拥有最高权限，可以操作内存、硬件和 CPU 核心；普通的 App 运行在用户空间，不能直接碰硬件）。进程 A 无法直接访问进程 B 的内存，是 Linux 的安全机制，为了进程隔离。要打破这种隔离，必须找一个“中间人”。这个中间人必须有权限访问所有进程的内存。在系统中，只有内核有这个权限。所以把 Binder 写成驱动，就能名正言顺地运行在内核空间，帮两个进程搬运数据。

###### binder_mmap 和常说的磁盘文件系统的 mmap 有什么区别呢？

前提，先明确：

+ 一个进程空间分为用户空间、内核空间（Kernel），即把进程内用户和内核隔离开来。
+ 所有进程共用 1 个内核空间。
+ 进程间，用户空间的数据不可共享，所以用户空间 = 不可共享空间。
+ 进程间，内核空间的数据可共享，所以内核空间 = 可共享空间。

比如从进程 A 发送数据到进程 B，三种方式的过程：

1）传统 IPC 方式（如 Socket、管道、消息队列）（核心逻辑：内核作为中转站，数据在用户态和内核态之间搬运两次）

- 第一步（拷贝）：进程 A 调用 `write()`。内核通过 `copy_from_user()` 将数据从进程 A 的用户空间拷贝到内核缓存区。
- 第二步（中转）：内核通知进程 B。
- 第三步（拷贝）：进程 B 调用 `read()`。内核通过 `copy_to_user()` 将数据从内核缓存区拷贝到进程 B 的用户空间。
- 拷贝次数：2 次。
- 媒介：内核内存（通常是临时申请的 buffer）。
- 缺点：大数据量传输时，CPU 忙于搬运数据，效率低下。

2）标准文件 mmap 方式（用于读写磁盘文件）（核心逻辑：通过页表映射，让用户空间直接看到内核的页缓存）

- 准备阶段：进程 B 对文件 fd 调用 mmap。内核建立用户虚拟地址到内核页缓存（Page Cache）的映射。
- 第一步（拷贝/IO）：内核将数据从磁盘读取到内核页缓存（这是由磁盘驱动完成的一次 DMA/拷贝）。
- 第二步（无拷贝读取）：由于建立了映射，进程 B 此时可以直接通过指针读取数据。不需要执行 read()，也就没有了从内核到用户空间的拷贝。
- 拷贝次数：1 次（从磁盘到内核内存）。
- 媒介：磁盘 + 内核 Page Cache。
- 特点：主要解决了文件 I/O 的性能问题。但在两个进程间通信时，它通常需要一个真实的文件作为媒介。

3）Binder mmap 方式（Android 高效 IPC）（核心逻辑：内核通过“双重映射”，让发送方的拷贝动作直接把数据送到接收方的家门口）

- 准备阶段（关键）：
  1. 接收进程 B 打开 /dev/binder 并调用 mmap。
  2. Binder 驱动申请物理内存页。
  3. 双重映射：驱动将这块物理内存同时映射到进程 B 的用户空间和内核虚拟空间。
- 第一步（拷贝）：发送进程 A 调用 ioctl 发送数据。内核通过 copy_from_user 将数据从进程 A 的用户空间直接拷贝到内核里的那段映射虚拟地址。
- 第二步（无拷贝接收）：由于这块内核内存和进程 B 的用户空间映射的是同一物理页，数据刚刚拷贝进去，进程 B 立即就能在自己的用户空间看到了。
- 拷贝次数：1 次（从进程 A 用户空间到内核/进程 B 共享区）。
- 媒介：物理内存（RAM）。
- 优点：不需要磁盘参与，实现了内存级别的高速跨进程传输。

其实也就是，binder_mmap 和磁盘没有任何关系。

+ 标准 mmap：虚拟内存 $\rightarrow$ 物理内存 $\rightarrow$ 磁盘文件。

+ Binder mmap：虚拟内存 $\rightarrow$ 物理内存 $\rightarrow$ 没了（纯内存，没有磁盘文件）。

###### 为什么不直接用共享内存的方式？这样不就实现 0 次拷贝吗？

最大的问题是安全性上，如果两个进程共享一块内存且都有写权限，一个进程崩溃或恶意修改数据，可能会直接导致另一个进程也挂掉。而 mmap 这种方式，接收方是只读的。

### Binder

> https://blog.csdn.net/carson_ho/article/details/73560642

![image-20261101202353499](../../assets/image-20261101202353499.png)

Binder 通信涉及四个核心角色：

+ Client（客户端）：发起远程调用的一方。通过 Binder 引用向服务端发送请求。
+ Server（服务端）：提供服务并处理请求的一方，通常把 Binder 对象注册出去。
+ ServiceManager：管理系统服务的注册与查询。客户端可以按服务名查询，获得对应的 Binder 引用。它本身也是一个特殊的 Binder 服务。
+ Binder 驱动：内核中的通信机制，负责传递事务数据、管理 Binder 对象引用，并把请求分发到目标进程。

典型流程是：

1. 服务端创建 Binder 服务，并向 ServiceManager 注册。
2. 客户端向 ServiceManager 查询服务，获得 Binder 引用。
3. 客户端通过该引用发起调用；请求经 Binder 驱动送到服务端。
4. 服务端处理请求，再通过驱动把结果返回给客户端。

```mermaid
sequenceDiagram
    participant S as Server (Stub)
    participant D as Binder Driver (/dev/binder)
    participant SM as ServiceManager
    participant C as Client (Proxy)

    Note over S, SM: 阶段一：服务注册
    S->>D: addService("name", binder_ref)
    D->>SM: 转发请求 (内核拷贝)
    SM-->>D: 确认注册成功
    D-->>S: 返回结果

    Note over C, SM: 阶段二：服务发现
    C->>D: getService("name")
    D->>SM: 转发查询请求
    SM-->>D: 返回对应的 IBinder 引用
    D-->>C: 获取到 Proxy 对象

    Note over C, S: 阶段三：跨进程调用
    C->>D: transact(code, data)
    D->>S: 唤醒并传递数据 (一次拷贝)
    S->>S: onTransact() 处理业务逻辑
    S-->>D: 返回结果 (reply)
    D-->>C: 收到响应
```

用一个例子进行演示，客户端调用远程 Service，让它计算两个整数的和。

1）服务端：实现 Binder

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.app">
    
    <application>
        <service
            android:name=".CalcService"
            android:exported="true">  <!-- 允许其他App调用 -->
            <!-- 可选：声明intent-filter，支持隐式调用 -->
            <intent-filter>
                <action android:name="com.example.app.ICalc" />
            </intent-filter>
        </service>
    </application>
</manifest>
```

```java
public class CalcService extends Service {
    // 接口描述符（Descriptor），客户端与服务端通过它校验接口身份
    // 一个Service可以对外提供多个Binder接口，每个接口通常都有自己的DESCRIPTOR，以避免将其他接口的请求按当前接口协议处理；同一个接口的多个方法共用一个DESCRIPTOR，靠事务码区分方法
    private static final String DESCRIPTOR = "com.example.app.ICalc";
    
    // 自定义业务方法的transaction code，从IBinder.FIRST_CALL_TRANSACTION（值为1）开始分配
    private static final int TRANSACTION_ADD = IBinder.FIRST_CALL_TRANSACTION;

    // 匿名内部类实现Binder，作为Service的通信端点
    private final IBinder binder = new Binder() {
        /**
         * 处理客户端发来的IPC请求
         * code：事务码；data：输入参数；reply：返回值；flags：调用标记（0，有返回值；FLAG_ONEWAY，不会有返回值，reply会被忽略）
         */
        @Override
        public boolean onTransact(int code, Parcel data, Parcel reply, int flags) throws RemoteException {
            // 处理Binder协议层的"查询接口描述符"请求。
            // 当底层框架、Native代码或调试工具调用getInterfaceDescriptor()时，会发送接口描述符，供查询方确认接口身份
            if (code == IBinder.INTERFACE_TRANSACTION) {
                reply.writeString(DESCRIPTOR);
                return true;
            }  
          
            // 处理自定义的add方法调用
            if (code == TRANSACTION_ADD) {
                // 校验接口描述符，确保data是发给本接口的Parcel
                data.enforceInterface(DESCRIPTOR);

                // 从Parcel中读取参数
                int a = data.readInt();
                int b = data.readInt();

                // 写入"无异常"标记，然后写入计算结果
                reply.writeNoException();
                reply.writeInt(a + b);
                return true; // 返回true表示已成功处理该code
            }

            // 未识别的code，交给父类处理（通常会返回false，触发客户端异常）
            return super.onTransact(code, data, reply, flags);
        }
    };

    @Override
    public IBinder onBind(Intent intent) {
        // 将Binder实例返回给客户端，客户端通过它发起IPC
        return binder;
    }
}
```

2）Manifest：让 Service 在独立进程运行

如果不设置 `android:process`，Service 默认与客户端处于同一进程；这时拿到的是本地 Binder 调用，不会经过真正的跨进程传输。

```xml
<service
    android:name=".CalcService"
    android:process=":remote"
    android:exported="false" />
```

3）客户端：绑定服务并发送事务

```java
public class CalcClient {
    private IBinder remoteBinder;
    private final Context context;

    // 用于在后台线程执行IPC调用，避免阻塞主线程
    private final ExecutorService executor = Executors.newSingleThreadExecutor();

    public CalcClient(Context context) {
        this.context = context.getApplicationContext();
    }

    // ServiceConnection监听绑定状态
    private final ServiceConnection connection = new ServiceConnection() {
        @Override
        public void onServiceConnected(ComponentName name, IBinder service) {
            remoteBinder = service;
            // 连接成功后，触发真正的调用
            doAdd(1, 2);
        }

        @Override
        public void onServiceDisconnected(ComponentName name) {
            remoteBinder = null;
        }
    };

    // 绑定服务
    public void bind() {
        // 如果不是一个工程，通过"com.example.remoteapp.CalcService"+setPackage()的方式
        Intent intent = new Intent(context, CalcService.class);
        context.bindService(intent, connection, Context.BIND_AUTO_CREATE);
    }

    // 解绑服务，防止内存泄漏
    public void unbind() {
        if (remoteBinder != null) {
            context.unbindService(connection);
            remoteBinder = null;
        }
        executor.shutdown();
    }

    // ============================================
    // 真正调用：在工作线程中执行IPC
    // ============================================
    public void doAdd(int a, int b) {
        if (remoteBinder == null) {
            Log.w("CalcClient", "Binder 尚未连接");
            return;
        }
        // transact()是同步阻塞调用，严禁在主线程执行
        executor.execute(() -> {
            try {
                int result = add(a, b);
                Log.d("CalcClient", a + " + " + b + " = " + result);
            } catch (RemoteException e) {
                Log.e("CalcClient", "IPC 调用失败", e);
            }
        });
    }

    // 底层IPC调用封装
    private int add(int a, int b) throws RemoteException {
        Parcel data = Parcel.obtain();
        Parcel reply = Parcel.obtain();

        try {
            // 写入接口Token，对应服务端enforceInterface()的校验
            data.writeInterfaceToken("com.example.app.ICalc");
            data.writeInt(a);
            data.writeInt(b);

            // 发送事务码TRANSACTION_ADD，同步等待服务端返回
            boolean handled = remoteBinder.transact(IBinder.FIRST_CALL_TRANSACTION, data, reply, 0);
            if (!handled) {
                throw new RemoteException("Unknown transaction");
            }

            // 读取服务端写入的异常信息（writeNoException/writeException）
            reply.readException();
            // 读取返回值
            return reply.readInt();
        } finally {
            reply.recycle();
            data.recycle();
        }
    }
}
```

4）在 Activity 中使用（完整生命周期示例）

```java
public class MainActivity extends AppCompatActivity {
    private CalcClient calcClient;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        
        calcClient = new CalcClient(this);
        calcClient.bind(); // 开始绑定
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        calcClient.unbind(); // 解绑，释放资源
    }
}
```

## Android中的 IPC 方式

### 使用 Bundle

Bundle 是 Android 里的键值对容器，用来在组件之间传递数据。 本质上是 `Map<String, Object>` 的封装，但针对 Android 场景做了优化。

支持的类型：

```java
// 基本类型
bundle.putInt("key", 123);
bundle.putString("name", "value");
bundle.putBoolean("flag", true);
bundle.putLong("timestamp", System.currentTimeMillis());

// 复杂类型
bundle.putParcelable("user", userObject);  // 实现Parcelable的对象
bundle.putSerializable("data", serializableObj);  // 实现Serializable的对象
bundle.putIntArray("ids", new int[]{1,2,3});
bundle.putStringArrayList("names", list);
```

常见用途：

1）Activity/Fragment 间通信

```java
// 发送方
Intent intent = new Intent(this, TargetActivity.class);
Bundle bundle = new Bundle();
bundle.putString("username", "John");
bundle.putInt("age", 25);
intent.putExtras(bundle);
startActivity(intent);

// 接收方
Bundle bundle = getIntent().getExtras();
if (bundle != null) {
    String name = bundle.getString("username");
    int age = bundle.getInt("age");
}
```

2）Fragment 参数传递

```java
// 创建Fragment时传参
MyFragment fragment = new MyFragment();
Bundle args = new Bundle();
args.putString("title", "首页");
fragment.setArguments(args);

// Fragment内部获取
String title = getArguments().getString("title");
```

3）状态保存

```java
@Override
protected void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    outState.putString("saved_text", editText.getText().toString());
}

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    if (savedInstanceState != null) {
        String text = savedInstanceState.getString("saved_text");
    }
}
```

Bundle 本质上就是一个 Map，内部使用 `ArrayMap<String, Object>`。那为什么不直接用 HashMap 呢？

+ HashMap 实现了 Java 标准的 Serializable 接口，所以处理序列化时会高度依赖反射；而 Bundle 是基于 Parcelable 里效率远高于 Serializable。虽然 Bundle 可以包含 Serializable 对象，但这些对象会被转成 byte[] 存储，传输时作为二进制流直接透传，不经过反序列化。
+ Bundle 的延迟解析是它能跨进程传递自定义类的关键。Intent 从组件 A 传递到组件 B 时，会经过 system_server（AMS/ATMS）中转，但系统进程并不需要、也无法解析 Bundle 中的自定义对象。实际上，Bundle 的内容始终以原始 Parcel 字节的形式被系统进程透传，系统进程全程不触发任何反序列化操作。直到组件 B 调用 `getParcelableExtra()` 等方法实际读取某个键时，才由 B 所在进程的 ClassLoader 完成反序列化，这就天然规避了系统进程缺少自定义类的问题。
+ ArrayMap（Android 专供），用两个紧凑数组（一个 int[] 存哈希值、一个 Object[] 交替存键值对）替代了 HashMap 的 Node 链表/红黑树结构，以牺牲插入删除性能为代价换取更低的内存占用，适合小数据量场景。
+ 可以限制值的类型，`Map<String, Object>` 可以放入任何对象，包括 View、Context 这类无法序列化的对象，问题要到运行时才会暴露。Bundle 只提供 `putInt()`、`putString()`、`putParcelable()` 等方法，从接口上限制只能放可序列化的数据。

另外它和 intent 什么关系？

- Intent 负责路由：系统根据 component、action、category 等信息找到目标组件。
- Bundle 负责携带数据，Intent 包含 Bundle。

```java
public class Intent implements Parcelable {
    private String mAction;          // 要做什么，例如ACTION_VIEW
    private Uri mData;               // 操作的对象
    private ComponentName mComponent;// 发给哪个组件
    private ArraySet<String> mCategories;
    private int mFlags;
    private Bundle mExtras;          // 附带数据
}
```

```java
Intent intent = new Intent();
intent.putExtra("id", 1);          // 懒初始化Bundle（mExtras），mExtras.putInt("id", 1)
intent.putExtras(bundle);          // 将传入Bundle的全部键值合并到mExtras
intent.getIntExtra("id", 0);       // mExtras.getInt("id", 0)
```

### 使用文件共享（不用）

两个进程通过读写同一个文件来交换数据，这个显然多进程下是不可靠的。

```java
// 进程A：把数据写到文件
File file = new File("/sdcard/data.txt");
FileWriter writer = new FileWriter(file);
writer.write("你好，这是进程A的数据");  // 写
writer.close();

// 进程B：从文件读取数据
FileReader reader = new FileReader(file);
// 读 → 得到 "你好，这是进程A的数据"
reader.close();
```

SharedPreferences 和上面本质上同理，只不过加了内存缓存机制，但仍然是不可靠的，并且已经废弃。

### 使用 Messenger

Messenger 是用 AIDL 写好的一个现成接口，不用 Messenger 类，手写 AIDL 也能达到同样效果。

```
客户端进程                              服务端进程
Messenger(客户端 Handler)  ◀──replyTo──  Messenger(服务端 Handler)
        │                                      ▲
        └──────────── Message ─────────────────┘
                   通过 Binder 传递
```

```java
// IMyMessenger.aidl
oneway interface IMyMessenger {
    void send(in Message message);
}
```

几个核心角色：

+ Messenger：Binder 代理的包装类。
+ Handler：消息处理器，消息的接收和处理者，只存在于服务端
+ Message：数据对象，传输的数据载体（what + Bundle + replyTo）

与 AIDL 的差别：

| 维度         | Messenger              | 自己写 AIDL              |
| ------------ | ---------------------- | ------------------------ |
| 接口         | 固定只有 send(Message) | 任意方法、任意参数       |
| 需要写 .aidl | 否                     | 是                       |
| 同步调用     | 否（oneway）           | 可以                     |
| 返回值       | 无，靠 replyTo 回传    | 方法直接返回             |
| 回调         | 手动用 replyTo         | 定义注册/注销方法        |
| 并发         | 单 Handler 串行        | 多线程并发，自己处理     |
| 代码量       | 几十行                 | 接口 + 实现 + 客户端逻辑 |
| 灵活性       | 低                     | 高                       |

例子：

服务端：

```java
public class MyService extends Service {

    private HandlerThread thread;
    private Messenger messenger;

    @Override
    public void onCreate() {
        super.onCreate();
        thread = new HandlerThread("Server");
        thread.start();

        Handler handler = new Handler(thread.getLooper()) {
            @Override
            public void handleMessage(Message msg) {
                if (msg.what == 1 && msg.replyTo != null) {
                    String name = msg.getData().getString("name", "world");
                    Message reply = Message.obtain(null, 2);
                    reply.getData().putString("result", "Hello, " + name);
                    try {
                        msg.replyTo.send(reply);
                    } catch (RemoteException ignored) { }
                }
            }
        };
        messenger = new Messenger(handler);
    }

    @Override
    public IBinder onBind(Intent intent) {
        return messenger.getBinder();
    }

    @Override
    public void onDestroy() {
        thread.quitSafely();
        super.onDestroy();
    }
}
```

客户端：

```java
public class ClientActivity extends AppCompatActivity {

    private Messenger server;

    // 收服务端回复
    private final Messenger client = new Messenger(new Handler(Looper.getMainLooper()) {
        @Override
        public void handleMessage(Message msg) {
            if (msg.what == 2) {
                Toast.makeText(ClientActivity.this,
                        msg.getData().getString("result"), Toast.LENGTH_SHORT).show();
            }
        }
    });

    private final ServiceConnection conn = new ServiceConnection() {
        @Override
        public void onServiceConnected(ComponentName name, IBinder binder) {
            server = new Messenger(binder);
            Message msg = Message.obtain(null, 1);
            msg.getData().putString("name", "Qoder");
            msg.replyTo = client;
            try {
                server.send(msg);
            } catch (RemoteException ignored) { }
        }

        @Override
        public void onServiceDisconnected(ComponentName name) {
            server = null;
        }
    };

    @Override
    protected void onStart() {
        super.onStart();
        bindService(new Intent(this, MyService.class), conn, BIND_AUTO_CREATE);
    }

    @Override
    protected void onStop() {
        unbindService(conn);
        super.onStop();
    }
}
```

### 使用 AIDL

AIDL 的本质就是一个代码生成器：你定义接口，AIDL 在编译时自动帮你生成 Stub（服务端模板）和 Proxy（客户端代理），功能上和手写 Binder 完全一样，只是省去了样板代码。

| 要做的事               | 手写 Binder                                                | AIDL                               |
| ---------------------- | ---------------------------------------------------------- | ---------------------------------- |
| 定义接口               | 手写 Java 接口，继承 `IInterface`                          | 写 `.aidl` 文件，声明方法即可      |
| 接口标识 DESCRIPTOR    | 手动定义字符串常量                                         | 自动生成（包名 + 接口名）          |
| 方法编号               | 手动定义 `TRANSACTION_xxx` 常量，两端必须一致              | 自动生成并保证一致                 |
| 服务端 Stub            | 手写 `Binder` 子类，在 `onTransact()` 里用 switch 分发方法 | 自动生成，只需实现业务方法         |
| 客户端 Proxy           | 手写代理类，每个方法都要调用 `transact()`                  | 自动生成                           |
| 参数序列化             | 手动按顺序 `writeXxx()`，另一端按相同顺序 `readXxx()`      | 自动生成，写入和读取的顺序一定匹配 |
| `in`/`out`/`inout`方向 | 自己决定参数要不要回写                                     | 用关键字声明，自动处理回写         |
| 异常传递               | 手动 `writeNoException()` / `readException()`              | 自动处理                           |
| `asInterface()`        | 同进程返回本地对象，跨进程返回 Proxy                       | 自动生成                           |
| 单向调用               | 手动传 `FLAG_ONEWAY`                                       | 加 `oneway` 关键字                 |

1）AIDL 接口定义

文件路径：`app/src/main/aidl/com/example/app/ICalc.aidl`

```java
// ICalc.aidl
package com.example.app;

interface ICalc {
    int add(int a, int b);
}
```

编译后，AIDL 工具会自动生成 `ICalc.java`，包含：
- `ICalc` 接口（定义方法）
- `ICalc.Stub`（抽象类，服务端继承它）
- `ICalc.Stub.Proxy`（内部类，客户端代理，AIDL 自动生成）

2）服务端：实现 Stub 的业务方法

```java
public class CalcService extends Service {
    
    // 创建Stub实例（使用AIDL的标准写法）
    private final ICalc.Stub binder = new ICalc.Stub() {
        @Override
        public int add(int a, int b) throws RemoteException {
            // 直接实现业务逻辑，不用关心Parcel、transact、code等底层细节
            return a + b;
        }
    };

    @Override
    public IBinder onBind(Intent intent) {
        return binder; // 返回Stub实例给客户端
    }
}
```

对比原生 Binder 的手写：省去了 `onTransact()`、`DESCRIPTOR`、`TRANSACTION_ADD`、`enforceInterface()`、`writeNoException()` 等所有模板代码。

3）客户端：使用 Proxy 调用远程方法

```java
public class MainActivity extends AppCompatActivity {
    private ICalc calcService;
    private ServiceConnection connection;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        connection = new ServiceConnection() {
            @Override
            public void onServiceConnected(ComponentName name, IBinder service) {
                // 连接成功后保存代理对象
                calcService = ICalc.Stub.asInterface(service);
            }

            @Override
            public void onServiceDisconnected(ComponentName name) {
                calcService = null;
            }
        };

        // 绑定服务
        Intent intent = new Intent(this, CalcService.class);
        bindService(intent, connection, Context.BIND_AUTO_CREATE);

        // 击按钮时按需调用
        Button btnCalc = findViewById(R.id.btn_calc);
        btnCalc.setOnClickListener(v -> {
            // 判空：确保服务已经绑定成功
            if (calcService == null) {
                Toast.makeText(this, "服务尚未连接", Toast.LENGTH_SHORT).show();
                return;
            }

            // 在后台线程执行IPC
            new Thread(() -> {
                try {
                    int result = calcService.add(1, 2);
                    Log.d("AIDL", "1 + 2 = " + result);
                    // 如需更新UI，切回主线程：
                    // runOnUiThread(() -> btnCalc.setText("结果: " + result));
                } catch (RemoteException e) {
                    Log.e("AIDL", "调用失败", e);
                }
            }).start();
        });
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        unbindService(connection);
    }
}
```

对比原生 Binder 的手写：省去了 `Parcel.obtain()`、`writeInterfaceToken()`、`transact()`、`readException()`、`readInt()`、`recycle()` 等。

4）Manifest 配置

```xml
<service
    android:name=".CalcService"
    android:process=":remote"
    android:exported="false" />
```

5）AIDL 自动生成的核心代码（了解即可）

AIDL 工具生成的 `ICalc.java` 大致长这样（简化版）：

```java
public interface ICalc extends android.os.IInterface {

    public int add(int a, int b) throws android.os.RemoteException;

    // ========== Stub：服务端继承 ==========
    public static abstract class Stub extends android.os.Binder implements ICalc {
        public static final String DESCRIPTOR = "com.example.app.ICalc";
        public static final int TRANSACTION_add = IBinder.FIRST_CALL_TRANSACTION + 0;

        public Stub() {
            // 把这个 Stub 和描述符挂到当前 Binder 对象上，供本进程 queryLocalInterface 查找
            this.attachInterface(this, DESCRIPTOR);
        }

        @Override
        public IBinder asBinder() {
            return this; // Stub 自己就是 Binder
        }

        @Override
        public boolean onTransact(int code, Parcel data, Parcel reply, int flags) throws RemoteException {
            switch (code) {
                case INTERFACE_TRANSACTION:
                    reply.writeString(DESCRIPTOR);
                    return true;

                case TRANSACTION_add:
                    data.enforceInterface(DESCRIPTOR);
                    int _arg0 = data.readInt();
                    int _arg1 = data.readInt();
                    int _result = this.add(_arg0, _arg1); // 调用子类写的实现
                    reply.writeNoException();
                    reply.writeInt(_result);
                    return true;
            }
            return super.onTransact(code, data, reply, flags);
        }

        // ========== Proxy：客户端代理 ==========
        private static class Proxy implements ICalc {
            private final IBinder mRemote;

            Proxy(IBinder remote) {
                mRemote = remote;
            }

            @Override
            public IBinder asBinder() {
                return mRemote; // 返回手里的远端 Binder
            }

            @Override
            public int add(int a, int b) throws RemoteException {
                Parcel _data = Parcel.obtain();
                Parcel _reply = Parcel.obtain();
                try {
                    _data.writeInterfaceToken(DESCRIPTOR);
                    _data.writeInt(a);
                    _data.writeInt(b);
                    mRemote.transact(Stub.TRANSACTION_add, _data, _reply, 0);
                    _reply.readException();
                    return _reply.readInt();
                } finally {
                    _reply.recycle();
                    _data.recycle();
                }
            }
        }

        // 本进程能查到本地接口就返回它，否则包一层 Proxy
        public static ICalc asInterface(IBinder obj) {
            if (obj == null) return null;
            IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
            if (iin != null && iin instanceof ICalc) {
                return (ICalc) iin; // 当前进程里就是这个 Stub，之后 add() 是普通 Java 调用
            }
            return new Proxy(obj); // 没有挂本地接口，之后 add() 走 transact
        }
    }
}
```

---

同一个 IBinder 代理对象的调用按发送顺序串行执行，不会并发；不同代理对象之间的调用互不干扰，执行顺序无法保证，所以服务端 Binder 一定要考虑并发问题。

```java
// === 客户端 ===
new ServiceConnection() {
    @Override
    public void onServiceConnected(ComponentName name, IBinder service) {
        // 这个service就是BinderProxy（代理对象）
        // 同一个ServiceConnection回调中的service始终是同一个代理对象
        mService = IMyAidlInterface.Stub.asInterface(service);
    }
}

// === 服务端 ===
public class CalcService extends Service {
    private final IMyAidlInterface.Stub mBinder = new IMyAidlInterface.Stub() {
        // 这是Binder实体（在服务端进程中唯一）
    };
    
    @Override
    public IBinder onBind(Intent intent) {
        return mBinder;  // 返回的是Binder实体
    }
}
```

#### 方向关键字（in/out/inout）

跨进程时，客户端和服务端不共享同一个 Java 对象。数据只能通过 Binder 的 `Parcel` 来回复制。`in`、`out`、`inout` 控制的就是：调用前要不要把对象序列化发给服务端，调用后要不要把服务端的结果写回客户端的原对象。`in`、`out`、`inout` 本质上是告诉 AIDL 编译器生成什么样的 Proxy/Stub 模板代码。

| 方向    | 请求时写入 `_data` | 服务端拿到的对象              | 返回时写入 `_reply` | 客户端对象                 |
| ------- | ------------------ | ----------------------------- | ------------------- | -------------------------- |
| `in`    | 写入               | 反序列化得到的新副本          | 不写                | 不变                       |
| `out`   | 不写               | `new UserInfo()` 创建的空对象 | 写入                | 被 `readFromParcel()` 覆盖 |
| `inout` | 写入               | 反序列化得到的新副本          | 写入                | 被 `readFromParcel()` 覆盖 |

下面用三个例子介绍下：

```java
package com.example.app;

import com.example.app.UserInfo;

interface IUserService {
    void inspect(in UserInfo user);
    void fill(out UserInfo user);
    void birthday(inout UserInfo user);
}
```

+ `in`：只发送，不写回。

```java
// 服务端
public void inspect(UserInfo user) {
    // 收到客户端传来的数据："小明", 20
    user.name = "服务端修改";
    user.age = 99;
}

// 客户端
UserInfo user = new UserInfo();
user.name = "小明";
user.age = 20;
service.inspect(user);
// 调用后依然是：
// user.name == "小明"
// user.age == 20
```

```java
// 客户端Proxy
public void inspect(UserInfo user) {
    Parcel _data = Parcel.obtain(), _reply = Parcel.obtain();
    _data.writeInterfaceToken(DESCRIPTOR);
    _data.writeTypedObject(user, 0);            // 把"小明",20序列化
    mRemote.transact(TRANSACTION_inspect, _data, _reply, 0);
    _reply.readException();
    // 结束，不读取user的任何结果
}

// 服务端Stub.onTransact
case TRANSACTION_inspect:
    UserInfo _arg0 = data.readTypedObject(UserInfo.CREATOR); // createFromParcel → 新对象
    this.inspect(_arg0);      // 修改的是服务端进程里的副本
    reply.writeNoException(); // 不写_arg0
```

+ `out`：不发送原内容，只取回结果。

```java
// 服务端
public void fill(UserInfo user) {
    // 不应依赖客户端原有的name、age
    user.name = "小红";
    user.age = 30;
}
// 客户端
UserInfo user = new UserInfo();
user.name = "小明";
user.age = 20;
service.fill(user);
// 调用后：
// user.name == "小红"
// user.age == 30
```

```java
// 客户端 Proxy
public void fill(UserInfo user) {
    _data.writeInterfaceToken(DESCRIPTOR);
    // 不写user
    mRemote.transact(TRANSACTION_fill, _data, _reply, 0);
    _reply.readException();
    if (_reply.readInt() != 0) {
        user.readFromParcel(_reply);   // 覆盖到客户端原来的对象上
    }
}

// 服务端 Stub.onTransact
case TRANSACTION_fill:
    UserInfo _arg0 = new UserInfo();   // 无参构造，name=null, age=0
    this.fill(_arg0);
    reply.writeNoException();
    reply.writeTypedObject(_arg0, PARCELABLE_WRITE_RETURN_VALUE);
```

因此，UserInfo 用作 `out` 参数时必须有无参构造函数，并且实现了 Parcelable 中的 `readFromParcel(Parcel)`。

+ `inout`：两个方向都做。

```java
// 服务端
public void birthday(UserInfo user) {
    // 收到："小明", 20
    user.age++;
}

// 客户端
UserInfo user = new UserInfo();
user.name = "小明";
user.age = 20;
service.birthday(user);
// 调用后：
// user.name == "小明"
// user.age == 21
```

```java
// Proxy：先writeTypedObject(user)，transact()后再user.readFromParcel(_reply)
// Stub：先readTypedObject得到副本，调用方法，再writeTypedObject(_arg0)写回
```

`Stub.asInterface()` 会先调用 `queryLocalInterface()`，如果服务在同一进程，它直接返回服务端的 `Stub` 对象，不经过 `Parcel`。这时传入的是普通 Java 引用，`in` 参数也会被服务端改掉，其语义会被修改。（为什么 AIDL 要实现非跨进程的调用？进程是部署配置决定的，不是代码决定的，只要在 Manifest 里加或去掉 `android:process=":remote"`，服务就会在独立进程和主进程之间切换，客户端代码不用改，`asInterface` 会自动选择直连或走 Binder；同一个 AIDL 接口既给自己进程内的模块用，也给其他 App）

---

但在实际开发中，AIDL 里的 out/inout 用得非常少，基本都是使用函数返回值的方式。out 出现的原因其实是为了匹配 Java 这种对象传递的思路，比如调用方创建一个对象，被调用方往里面写入数据，然后调用方可以直接读取该对象里面的数据。但跨进程调用只能复制数据，不能共享对象引用，所以就引入了 out/inout，模拟这种效果。

为什么基本类型为什么不用这些？就像我上面说的原因，因为它不是对象。

#### oneway 异步调用

最典型的场景是服务端回调客户端的时候会使用，下文会介绍。

```java
interface IUserService {
    oneway void report(in UserInfo user);   // 单个方法oneway
    void birthday(inout UserInfo user);     // 普通同步方法
}

oneway interface IUserCallback {            // 整个接口所有方法都是oneway
    void onUserChanged(in UserInfo user);
}
```

```java
// 普通方法
mRemote.transact(CODE, _data, _reply, 0);   // 阻塞，直到服务端执行完
_reply.readException();                     // 读取异常和out数据

// oneway方法
mRemote.transact(CODE, _data, null, IBinder.FLAG_ONEWAY);
// Binder收下数据后立即返回，不传_reply
```

因为不等待，也就没有 `_reply`，所以：

- 返回值只能是 `void`；
- 参数只能是 `in`，不能有 `out` 或 `inout`；
- 服务端抛出的异常，客户端收不到。

注意：

+ 异步缓冲区很小，大约只有 Binder 缓冲区的一半，频繁发送或发送大数据，可能导致事务失败（TransactionTooLargeException）。为什么上限 1MB？Binder 定位是控制通道（命令 + 小参数），不是数据通道。它的机制是任何进程首次用 Binder 时都要 mmap 预留 1MB 缓冲区的虚拟地址（App 进程启动即与 AMS 通信，等于人人都有），第一次有事务往缓冲区某处写数据时，触发缺页，进行分配，事务进行中时不可 swap。这样全系统几百进程，最坏就会有几百 MB 不可回收内存，另外如果缓冲区调大，这个上限全系统同步放大。

  ```
  Binder缓冲区（1MB，接收进程内所有事务共享）
  ┌─────────────────────────────────────┐
  │           统一空闲池                 │
  │                                     │
  │  同步事务：可用全部空闲空间           │
  │  异步事务(oneway)：累计占用 ≤ 一半    │
  └─────────────────────────────────────┘
  ```
  
+ 同进程调用时，oneway 不生效，因为会直接调用本地方法，会在调用方线程上同步执行。

+ 如果需要结果，可以在参数里传一个 oneway 回调接口，让服务端处理完后再回调客户端。

#### 回调机制

AIDL 回调 = 客户端把自己的 Stub 注册给服务端，服务端通过对应的 Proxy 反向调用客户端。

- 正向调用（注册/发任务）：客户端是 Client（用 Proxy），服务端是 Server（执行 Stub）。
- 反向回调（通知结果）：服务端变成 Client（用 Proxy），客户端变成 Server（执行 Stub）。

标准实战写法：

1）定义两个 AIDL 接口

```java
// IRemoteCallback.aidl
interface IRemoteCallback {
    void onProgress(int progress);     // 默认同步调用（阻塞服务端，直到客户端执行完）
    oneway void onDone(String result); // 异步调用（非阻塞，发完即返回，不阻塞服务端）
}

// IRemoteService.aidl
import com.example.IRemoteCallback;
interface IRemoteService {
    void registerCallback(IRemoteCallback cb);
    void unregisterCallback(IRemoteCallback cb);
    void startTask();
}
```

2）服务端：使用 `RemoteCallbackList` 管理回调

```java
public class RemoteService extends Service {

    /**
     * 跨进程回调管理器
     *
     * 为什么不用 ArrayList？
     * 1. 同一客户端回调跨进程传递时，服务端每次 asInterface() 都会 new 一个新的 Proxy，
     *    ArrayList.remove() 依赖 equals()，会导致注销失败。
     * 2. RemoteCallbackList 以 cb.asBinder()（底层同一个 BinderProxy）作为 Map 的 key，
     *    注册和注销才能准确匹配。
     * 3. 内部通过 linkToDeath 自动监听客户端死亡并清理回调，且注册/注销线程安全。
     */
    private final RemoteCallbackList<IRemoteCallback> mCallbacks = new RemoteCallbackList<>();

    private final IRemoteService.Stub mBinder = new IRemoteService.Stub() {
        @Override
        public void registerCallback(IRemoteCallback cb) {
            // cb 是 IRemoteCallback.Stub.Proxy，cb.asBinder() 是底层 BinderProxy
            if (cb != null) {
                mCallbacks.register(cb);
            }
        }

        @Override
        public void unregisterCallback(IRemoteCallback cb) {
            // 仅客户端主动解绑时调用；若客户端异常死亡，RemoteCallbackList 会通过 DeathRecipient 自动清理
            if (cb != null) {
                mCallbacks.unregister(cb);
            }
        }

        @Override
        public void startTask() {
            // Binder 方法运行在 Binder 线程池，耗时操作需切到工作线程，让 startTask() 尽快返回
            new Thread(() -> {
                try {
                    Thread.sleep(2000);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
                notifyDone("任务完成");
            }).start();
        }
    };

    /**
     * 广播通知所有客户端
     *
     * 关键约束：
     * 1. beginBroadcast() 和 finishBroadcast() 必须成对调用（finish 放 finally）。
     * 2. 不支持并发/重入调用 beginBroadcast()，否则抛 IllegalStateException，多线程触发需加 synchronized。
     * 3. 广播期间其他线程可正常 register/unregister（因为内部已复制快照），不会抛 ConcurrentModificationException。
     */
    private synchronized void notifyDone(String result) {
        int n = mCallbacks.beginBroadcast();
        try {
            for (int i = 0; i < n; i++) {
                try {
                    // 取出 IRemoteCallback.Stub.Proxy，经 Binder 驱动反向调用客户端 Stub
                    mCallbacks.getBroadcastItem(i).onDone(result);
                } catch (RemoteException e) {
                    // 客户端已死或连接断开，RemoteCallbackList 会自动清理，无需手动移除
                }
            }
        } finally {
            mCallbacks.finishBroadcast();
        }
    }

    @Override
    public IBinder onBind(Intent intent) {
        return mBinder; // 返回 Stub 实体；跨进程时驱动转为 BinderProxy 交给客户端
    }

    @Override
    public void onDestroy() {
        mCallbacks.kill(); // 清空回调并解除所有 DeathRecipient 监听，防止内存泄漏
        super.onDestroy();
    }
}
```

3）客户端：实现回调 `Stub` 并注册

```java
// 客户端实现回调的真实对象（Stub）
private final IRemoteCallback.Stub mCallback = new IRemoteCallback.Stub() {
    @Override
    public void onProgress(int p) {
        // 运行在客户端的 Binder 线程池，更新 UI 必须切回主线程
        mHandler.post(() -> updateUi(p));
    }

    @Override
    public void onDone(String r) {
        mHandler.post(() -> showResult(r));
    }
};

private final ServiceConnection mConn = new ServiceConnection() {
    @Override
    public void onServiceConnected(ComponentName name, IBinder service) {
        mService = IRemoteService.Stub.asInterface(service);
        try {
            mService.registerCallback(mCallback); // 把自己的 Stub 传给服务端
            mService.startTask();
        } catch (RemoteException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void onServiceDisconnected(ComponentName name) {
        mService = null;
    }
};

@Override
protected void onDestroy() {
    try {
        if (mService != null) {
            mService.unregisterCallback(mCallback);
        }
    } catch (RemoteException ignored) {}
    unbindService(mConn);
    super.onDestroy();
}
```

----

底层展开对比：普通调用 vs 回调调用

1）普通调用（客户端 → 服务端，以 `ICalc.add(1, 2)` 为例）

```java
// 客户端进程：ICalc.Stub.Proxy.add
data.writeInt(a);
data.writeInt(b);
mRemote.transact(TRANSACTION_add, data, reply, 0); // mRemote = 指向服务端的 BinderProxy
return reply.readInt();                            // 同步阻塞，直到读出结果 3

// 服务端进程：ICalc.Stub.onTransact
case TRANSACTION_add:
    int a = data.readInt(), b = data.readInt();
    int result = this.add(a, b);                   // 执行服务端实现
    reply.writeInt(result);
```

2）回调调用（先注册，再反向调用）

阶段 A：注册回调（客户端 → 服务端，正常正向调用）

```java
// 客户端进程：IRemoteService.Stub.Proxy.registerCallback
data.writeStrongBinder(cb.asBinder());             // 写入客户端的 Stub（Binder 实体）
mRemote.transact(TRANSACTION_registerCallback, data, reply, 0);

// 服务端进程：IRemoteService.Stub.onTransact
case TRANSACTION_registerCallback:
    IBinder b = data.readStrongBinder();                      // 驱动已转为 BinderProxy
    IRemoteCallback cb = IRemoteCallback.Stub.asInterface(b); // 包装为 IRemoteCallback.Stub.Proxy
    this.registerCallback(cb);                                // 存入 RemoteCallbackList
```

阶段 B：触发回调（服务端 → 客户端，角色反转）

```java
// 服务端进程：IRemoteCallback.Stub.Proxy.onDone
data.writeString(r);
// 若接口声明了 oneway，flags 为 IBinder.FLAG_ONEWAY 且无需等待 reply；否则为 0（同步阻塞）
mRemote.transact(TRANSACTION_onDone, data, null, IBinder.FLAG_ONEWAY); // mRemote = 指向客户端的 BinderProxy

// 客户端进程：IRemoteCallback.Stub.onTransact
case TRANSACTION_onDone:
    this.onDone(data.readString());                // 最终执行客户端的 mCallback.onDone()
```

#### 常见异常

+ DeadObjectException：发起 IPC 时，对端进程已经死了，持有的 BinderProxy 失效。

+ TransactionTooLargeException：单次或并发 Binder 传输的数据超过了 Binder 缓冲区上限（约 1MB，且是进程内所有正在进行的 Binder 事务共享的），常见于在 AIDL 里直接传大图 Bitmap 或超大列表。单次 Binder 传输尽量控制在几十 KB 以内，不要逼近 1MB，因为你永远不知道同一时刻还有没有其他线程或其他进程也在往这个目标进程发数据。
  + 发请求（客户端 → 服务端）：数据拷进服务端的 1MB 缓冲区 → 请求参数太大，爆的是服务端的缓冲区。
  + 写返回（服务端 → 客户端）：返回值拷进客户端的 1MB 缓冲区 → 返回结果太大，爆的是客户端的缓冲区。

+ 其他 Exception：白名单中的原样透传，比如 SecurityException、IllegalArgumentException 等。白名单外的 RuntimeException 会降级成 RuntimeException，只保留 message；自定义异常想原样到达客户端，必须实现 Parcelable，并且客户端需原样定义好。

  + 实现这些本质是通过 `reply.writeException()`、`reply.readException()` 实现的。

  + 其他错误官方推荐通过 `ServiceSpecificException` 的方式。

    ```java
    // 错误码常量可以定义在 AIDL 里（int ERROR_IO = 1），两端共享
    throw new ServiceSpecificException(ERROR_IO, e.getMessage());
    
    // 客户端
    ry {
        ...
    } catch (ServiceSpecificException e) {
        if (e.errorCode == IRemoteService.ERROR_IO) {
            ...
        }
    }
    ```

另外 oneway 方式是不能 throw Exception 的，因为它没有 reply。

#### 死亡通知

死亡通知解决的是"对端进程死了，客户端如何及时知道"的问题：不必等到下次 transact 抛出 DeadObjectException 才发现。客户端在拿到的 BinderProxy 上调用 `linkToDeath()` 注册一个 `IBinder.DeathRecipient`；当服务端进程退出（crash、被杀、正常结束）时，Binder 驱动在释放其节点时发出死亡通知，客户端在 Binder 线程中收到 `binderDied()` 回调，可据此清理引用或发起重连。注意它只对跨进程 Binder 有效，同进程的本地 Binder 不会触发。前面学的 `RemoteCallbackList` 内部正是靠 `linkToDeath()` 感知客户端进程死亡，自动剔除失效的回调。

```java
private final IBinder.DeathRecipient mDeathRecipient = new IBinder.DeathRecipient() {
    @Override
    public void binderDied() {
        if (mService != null) {
            mService.asBinder().unlinkToDeath(this, 0); // 解除监听
            mService = null;
        }
        // 在这里触发重连逻辑（如重新bindService）
    }
};

// 绑定成功后注册死亡代理
mService = IRemoteService.Stub.asInterface(service);
service.linkToDeath(mDeathRecipient, 0);
```

那 `ServiceConnection.onServiceDisconnected()` 不够吗？但它的覆盖面窄，只存在于 `bindService()` 这一种拿 Binder 的方式。`ServiceManager.getService()` 拿的系统服务、AIDL 二次返回的子 Binder、Bundle 里传递的 Binder 都没有 ServiceConnection，`onServiceDisconnected()` 感知不到。

```java
// 系统服务（AMS、WMS、PackageManagerService等）不是用bindService绑定的，而是直接按名字从ServiceManager取
IBinder b = ServiceManager.getService("window");
IWindowManager wm = IWindowManager.Stub.asInterface(b);

// 你bind了一个服务，但它的AIDL方法又返回了新的Binder接口：
// IRemoteService.aidl
interface IRemoteService {
    IRemoteService2 createService();   // 返回的又是一个Binder
}

// Binder可以塞进Bundle跨进程传递 
Bundle result = new Bundle();
result.putBinder("worker", myWorkerBinder);
return result;
```

#### 调用方身份

Binder 跨进程调用时，内核会把调用方的身份（UID/PID）附着在被调方处理这次调用的**线程**上。被调方可以通过下面的 API 读到它，也可以临时“切换”回自己的身份。

1）读取调用方身份

在服务端里，获取发起这次 IPC 的客户端进程的 UID（应用身份）和 PID（进程 ID），这两个值由 Binder 驱动从内核直接写入，客户端无法伪造，专门用于服务端鉴权。

```java
int uid = Binder.getCallingUid();   // 调用方进程的 UID
int pid = Binder.getCallingPid();   // 调用方进程的 PID
```

2）切换身份

假设 App A 调用服务 B，服务 B 校验完 App A 合法后，B 需要去调另一个服务 C，但此时 Binder 线程里记录的“调用方身份”还是 App A 的 UID，直接调 C，如果 C 中有鉴别 B 身份的逻辑，将会无法调用。所以要先清除调用方身份，调完再恢复。这个机制目的就是让服务端能用 `getCallingUid()` 知道是谁在调它。（Binder 身份是线程局部的，如果你在 B 里开一个新的线程调用 C，那将是以 B 的身份调用，但这样 A 的调用从同步变成了异步）

```java
final long token = Binder.clearCallingIdentity();   // 把线程当前的Binder身份存入返回的token，暂存调用方身份，切回自己
try {
    // 这里Binder.getCallingUid()==本进程UID
    doWork();
} finally {
    Binder.restoreCallingIdentity(token);           // 把token里的身份写回当前线程，还原为调用方身份
}
```

#### 名次大解析

```java
IMyService.aidl
        ↓ AIDL 编译器
IMyService.java
        ├── IMyService 接口
        ├── IMyService.Stub
        └── IMyService.Stub.Proxy

public interface IMyService extends android.os.IInterface {

    String getName() throws RemoteException;

    abstract class Stub extends Binder implements IMyService {
        // 服务端接收和分发 Binder 调用
    }

    // 生成代码中还包含客户端代理
    class Proxy implements IMyService {
        // 把 getName() 转成 Binder transact 调用
    }
}
```

```
客户端代码
   ↓ 调用
IMyService.Stub.Proxy     // AIDL 业务代理：写 Parcel、调用 transact
   ↓ 持有
android.os.BinderProxy    // 远程 Binder 的本地句柄
   ↓ Binder 驱动
IMyService.Stub           // 服务端 Binder：onTransact 分发请求
   ↓ 调用
你的业务实现
```

```
客户端 bindService()
   ↓
ServiceConnection.onServiceConnected(ComponentName name, IBinder service)
   ↓
service 的实际类型通常是 android.os.BinderProxy
   ↓
IMyService.Stub.asInterface(service)
   ↓
queryLocalInterface(DESCRIPTOR)
   ↓ 先在本地判断能不能直接调用；不能，才创建Proxy，后续通过transact()跨进程调用
new IMyService.Stub.Proxy(service)
   ↓
客户端myService保存这个Proxy实例
   ↓
myService.getName()
   ↓
IMyService.Stub.Proxy.getName()
   ↓ 写入接口标识、事务编号、方法参数到Parcel
this.mRemote.transact(TRANSACTION_getName, data, reply, 0)
   ↓ this.mRemote就是上面保存的BinderProxy（IBinder service）
BinderProxy.transact()
   ↓ 进入 native 层
Binder 驱动
   ↓ 跨进程传输
服务端 IMyService.Stub.onTransact()
   ↓ 根据 TRANSACTION_getName 分发
从 Parcel 读取参数
   ↓
调用你的业务实现 getName()
   ↓
把返回值写入 reply Parcel
   ↓ Binder 驱动返回
客户端 Proxy 从 reply 读取返回值
   ↓
客户端拿到 getName() 的结果



【初始化：拿到Binder，创建代理】

客户端bindService()
   ↓
ServiceConnection.onServiceConnected(ComponentName name, IBinder service)
   ↓ service跨进程时就是BinderProxy
IMyService.Stub.asInterface(service)
   ↓
service.queryLocalInterface(DESCRIPTOR)
   ↓ 只做本地查询；BinderProxy返回null，不发生IPC
asInterface内部创建IMyService.Stub.Proxy
   ↓ 示意写法：new IMyService.Stub.Proxy(service)（实际生成代码里是new Proxy(service)）
this.mRemote = service
   ↓ mRemote保存的就是这个BinderProxy
返回IMyService.Stub.Proxy实例
   ↓ 因为它implements IMyService
客户端用IMyService类型保存为myService


【调用：发起事务，服务端执行】

myService.getName()
   ↓ 运行时实际执行
IMyService.Stub.Proxy.getName()
   ↓ 写接口标识、方法参数到Parcel
this.mRemote.transact(TRANSACTION_getName, data, reply, 0)
   ↓ this.mRemote就是BinderProxy
BinderProxy.transact()
   ↓ 进入native层
Binder驱动
   ↓ 跨进程传输
服务端IMyService.Stub.onTransact(code, data, reply, flags)
   ↓ 校验接口标识、读取参数、按code分发
调用你的业务实现getName()


【返回：写回结果，客户端读取】

服务端把返回值写入reply Parcel
   ↓ 通常先writeNoException()，再写结果
Binder驱动返回
   ↓
客户端Proxy从reply读取异常状态和返回值
   ↓
客户端拿到getName()的结果
```

回掉写法的一些问题：

1）BinderProxy 是啥？

由于跨进程内存隔离，真正的 `IRemoteCallback.Stub` 对象活在客户端进程的堆内存中，服务端不可能直接持有它的 Java 引用。因此客户端把 `Stub` 传过去时，Binder 驱动在内核中做了转换：

- 客户端发出：Binder 实体（`BINDER_TYPE_BINDER`）。
- 服务端收到：Binder 引用句柄（`BINDER_TYPE_HANDLE`），在 Java 层表现为 BinderProxy。

(同进程场景不走 Binder 驱动，直接传递原对象引用；`asInterface()` 会通过 `queryLocalInterface()` 直接返回原 `Stub` 实体)

2）为什么还要在 BinderProxy 外再包一层 `Stub.Proxy`？

`data.readStrongBinder()` 拿到的 BinderProxy 是底层通用通信对象，只认 `transact(code, data, reply, flags)`，不认识业务方法（如 `onDone(String result)`）。

`IRemoteCallback.Stub.asInterface(b)` 将其包装为 `IRemoteCallback.Stub.Proxy`（内部持有 `mRemote = b`），负责把业务方法“翻译”成 Binder 通信：

谁收到裸 IBinder，谁就调 asInterface。

- bindService 让**客户端**收到裸 IBinder → 客户端在 `onServiceConnected` 调 `ICalc.Stub.asInterface()`。
- registerCallback 让**服务端**收到裸 IBinder → 服务端在 `onTransact` 调 `IRemoteCallback.Stub.asInterface()`。

不用 AIDL、纯原生 Binder 的写法，根本没有 Stub、Proxy 和 asInterface——客户端直接拿裸的 IBinder调 transact()，服务端直接继承 Binder 重写 `onTransact()`：

- **原生 Binder**：只有 `IBinder.transact()` 和 `Binder.onTransact()`，每次调用都要自己管 `code`、手动打包/拆包 `Parcel`、手动 `recycle()`，非常繁琐且易错。
- **AIDL**：本质只是个**代码生成工具**——帮你把上面那套 Parcel 打包/拆包模板代码封装成 Stub（服务端）和 Proxy（客户端），再配一个 `asInterface()` 帮你把裸 IBinder 包成 Proxy，让你能直接写 `calcService.add(1, 2)`。

### 使用 ContentProvider

ContentProvider 是系统预先定义好接口的 Binder 服务。AIDL 让你自己定义接口，ContentProvider 则把接口固定为增删改查，结构和 AIDL 生成的代码几乎一样。后文会详细介绍细节。

### 使用 Socket（少见）

同一设备上 Android 应用的 Java/Kotlin 代码之间通信，优先用 Binder 系方案（AIDL、Messenger、ContentProvider）；只有在**跨语言、跨设备、大数据流、协议受限**时才选 Socket。

- 跨语言：对端是 C/C++ native 进程等非 Java 进程，常用 LocalSocket（Unix Domain Socket）。
- 跨设备：Binder 只能用于本机进程间，手机与电脑、手机之间、手机与硬件设备之间只能走网络（TCP/UDP）。
- 大数据流：Binder 缓冲区约 1MB，且由整个进程共享，只适合方法调用，不适合持续传输音视频或大文件。（本机进程之间传大数据，也可以考虑管道 ParcelFileDescriptor 或共享内存 SharedMemory）
- 协议受限：需要自定义二进制协议，或对接已有 TCP 服务、移植跨平台通信代码。
- 系统层：Zygote、adb、logd 都基于 Socket。

（与 OkHttp 的关系：OkHttp 是基于 Socket 的 HTTP/WebSocket 客户端。它不能当服务端，也不支持自定义协议和 UDP，所以替代不了 Socket）

## Binder 连接池

Binder 连接池是一种应用层 IPC 架构：每个客户端进程只绑定一个 Service，再通过统一的 Binder 查询接口获取不同的业务接口，相当于是一个注册表或远程服务门面。

假设服务端进程提供三个 AIDL 接口：

```
ICompute          计算服务
ISecurityCenter   安全服务
IDownloadManager  下载服务
```

如果每个接口都对应一个 Service：

```
客户端
 ├── bind ComputeService
 ├── bind SecurityService
 └── bind DownloadService
```

会产生以下问题：Service 数量随业务增加，客户端需要维护多个 ServiceConnection，每个模块都要处理绑定成功、连接断开和 Binder 死亡，代码重复。

Binder 连接池将结构改为：

```
客户端
   │
   │ 一次bindService()
   ▼
BinderPoolService
   │
   ▼
IBinderPool
   │
   ├── ICompute
   ├── ISecurityCenter
   └── IDownloadManager
```

客户端先获取总入口，再根据业务类型获取具体接口。

```
客户端进程                                  服务端进程
    │                                          │
    │ bindService()                            │
    │─────────────────────────────────────────▶│
    │                                          │ onBind()
    │◀─────────────────────────────────────────│
    │ 返回IBinderPool的Binder               │
    │                                          │
    │ queryBinder(COMPUTE)                     │
    │─────────────────────────────────────────▶│
    │                                          │ 返回compute Binder
    │◀─────────────────────────────────────────│
    │                                          │
    │ ICompute.Stub.asInterface(binder)        │
    │ 得到ICompute.Proxy                       │
    │                                          │
    │ compute.add(1, 2)                        │
    │─────────────────────────────────────────▶│
    │                                          │ ComputeImpl.add()
    │                                          │ 运行在Binder工作线程
    │◀─────────────────────────────────────────│
    │ 返回计算结果                             │
```

代码实现：

+ IBinderPool：定义统一的 Binder 查询接口
+ BinderPoolImpl：保存业务 Binder，并根据编号返回对应对象
+ BinderPoolService：对外提供 BinderPoolImpl
+ 客户端连接管理器：负责绑定、解绑、连接状态、死亡通知和重连
+ 业务 AIDL 接口：提供真正的计算、安全、下载等能力

SDK-Binder：

```java
// 定义统一查询接口
// IBinderPool.aidl
interface IBinderPool {
    IBinder queryBinder(int binderCode);
}

// 业务接口仍然独立定义
// ICompute.aidl
interface ICompute {
    int add(int a, int b);
}
// ISecurityCenter.aidl
interface ISecurityCenter {
    String encrypt(String content);
}

// 定义业务编号
public final class BinderCode {
    public static final int COMPUTE = 1;
    public static final int SECURITY = 2;

    private BinderCode() {
    }
}
```

服务端实现：

```java
// 实现业务接口
public class ComputeImpl extends ICompute.Stub {
    @Override
    public int add(int a, int b) {
        return a + b;
    }
}
public class SecurityCenterImpl extends ISecurityCenter.Stub {
    @Override
    public String encrypt(String content) {
        return content;
    }
}
```

```java
// 实现Binder分发器
public class BinderPoolImpl extends IBinderPool.Stub {
    private final ICompute.Stub compute = new ComputeImpl();
    private final ISecurityCenter.Stub securityCenter = new SecurityCenterImpl();

    @Override
    public IBinder queryBinder(int binderCode) {
        switch (binderCode) {
            case BinderCode.COMPUTE:
                return compute;
            case BinderCode.SECURITY:
                return securityCenter;
            default:
                return null;
        }
    }
}
```

```java
// 提供统一Service
public class BinderPoolService extends Service {
    private final IBinderPool.Stub binderPool = new BinderPoolImpl();
 
    @Override
    public IBinder onBind(Intent intent) {
        return binderPool;
    }
}
```

客户端实现：

```java
// 获取总入口
private final ServiceConnection serviceConnection = new ServiceConnection() {
    @Override
    public void onServiceConnected(ComponentName name, IBinder service) {
        IBinderPool binderPool = IBinderPool.Stub.asInterface(service);
        onBinderPoolReady(binderPool);
    }

    @Override
    public void onServiceDisconnected(ComponentName name) {
        onBinderPoolUnavailable();
    }
};

// 绑定总服务
Intent intent = new Intent(appContext, BinderPoolService.class);
appContext.bindService(intent, serviceConnection, Context.BIND_AUTO_CREATE);
```

```java
// 查询并调用业务接口
private void onBinderPoolReady(IBinderPool binderPool) {
    ioExecutor.execute(() -> {
        try {
            IBinder binder = binderPool.queryBinder(BinderCode.COMPUTE);

            if (binder == null) {
                return;
            }

            ICompute compute = ICompute.Stub.asInterface(binder);

            int result = compute.add(1, 2);
        } catch (RemoteException e) {}
    });
}
```

注意上面是连接池，并不是线程池。每个使用 Binder 的进程都有一组专门处理入站 IPC（别人调我）的线程，默认最多 15 个，内核按需拉起（由内核驱动和用户态 ProcessState / IPCThreadState 共同管理），别人调你的 AIDL 方法，跑在 `Binder:xxx` 线程（线程名可查，`Binder:<pid>_<序号>`，比如 `Binder:1234_3`）。

## 选用合适的 IPC 方式

| IPC 方式                                                     | 核心特点                           | 什么时候选                                                 | 限制 / 注意点                                                |
| ------------------------------------------------------------ | ---------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| **BroadcastReceiver**                                        | 一对多、异步、松耦合               | 全局 / 跨进程事件通知                                      | Android 8+ 隐式广播大幅受限；不适合高频 / 大数据；注意权限；App 内事件优先用 Flow/LiveData |
| **ContentProvider**                                          | 底层 Binder，标准 CRUD 接口        | 跨进程共享结构化数据（数据库）或文件（`FileProvider`）     | 偏数据访问，不适合通用 RPC（有 `call()` 但不推荐滥用）       |
| **Messenger**                                                | 底层 AIDL + Handler，串行队列      | 一对一单消息通信，无需并发、无需返回值                     | 串行执行不支持高并发；只传 `Message`/`Bundle`，非方法级 RPC；要返回值/并发就换 AIDL |
| **AIDL**                                                     | 直接封装 Binder，支持多线程并发    | 高频、复杂 RPC、需双向回调、服务端需并发处理               | 需自行保证线程安全；单次传输受 ~1MB 限制；接口多时配合 Binder 连接池 |
| **共享内存**（`SharedMemory` API 27+ / 旧 `Ashmem`，配合 Binder 传 fd） | 共享内存，数据近乎零拷贝           | 传输大数据（图片、音视频帧、大文件），绕过 Binder 1MB 限制 | 需自己处理同步 / 锁；新代码优先 `SharedMemory`               |
| **Socket / LocalSocket**                                     | 流式传输，支持跨设备或 Native 通信 | 持续流式数据、与 Native 守护进程通信、跨设备 / 跨语言      | 拷贝开销高于 Binder（Binder 一次拷贝，Socket 两次）；需自定义协议与鉴权 |
| 文件 / 键值共享（MMKV / 数据库）                             | 持久化存储                         | 低并发、非实时的配置或数据共享                             | 朴素文件读写无实时通知；原生 `SharedPreferences` 多进程不安全；MMKV（mmap + 多进程模式）支持多进程与变更通知 |

一句话选型口诀：

- **传事件** → Broadcast
- **共享数据 / 文件** → ContentProvider
- **一对一简单消息、不要返回值** → Messenger
- **复杂 / 高并发 RPC、要返回值** → AIDL
- **传超大块数据** → Binder 传 fd + 共享内存（`SharedMemory`）
- **长连接流式 / 跨设备 / 跨语言** → Socket
- **低并发非实时配置共享** → MMKV / 数据库

三个高频纠结点：

- **Messenger vs AIDL**：不要返回值、量小、可串行 → Messenger；要返回值 / 并发 / 多接口 → AIDL。
- **AIDL vs ContentProvider**：传"**行为 / 方法**" → AIDL；传"**数据 / 记录**" → ContentProvider（底层都是 Binder）。
- **什么时候才用 Socket**：只有跨网络、跨语言、非 Binder 环境；同设备 App 间优先 Binder 系。

底层机制小结：

- **Binder 系**（Intent、Broadcast、ContentProvider、Messenger、AIDL）本质都走 Binder，一次拷贝，同机高效。
- **Messenger = AIDL 的轻量封装**，串行、单向为主，没过时，只是场景窄。
- **大数据**用共享内存传 fd 绕过 1MB；**跨设备 / 跨语言**才用 Socket。
- **不要用**朴素文件读写或 `SharedPreferences` 多进程模式做实时 IPC。







