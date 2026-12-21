#### 什么是 RemoteViews？

RemoteViews 本质上它不是一个真正的 View，而是一组跨进程描述 View 层级与更新操作的指令集合。

* 实现了 Parcelable 接口，可通过 Binder 跨进程传输。
* 它所描述的 View 运行在其他进程（宿主进程）中，本进程无法直接 `findViewById()` 操作。
* 两大核心应用场景：
  * 通知栏（Notification）：运行在 SystemUI 进程。
  * 桌面小组件（AppWidget）：运行在 Launcher（桌面）进程。







RemoteViews 本质是一份可序列化的"操作录像"——把你的布局资源 ID 和一组反射 setter 指令（`setTextViewText` 等）跨进程传给宿主（Launcher/SystemUI），由宿主充气渲染。充气时宿主会 `createPackageContext(包名, CONTEXT_INCLUDE_CODE)` 加载你的资源和代码，所以"宿主没有你的 ClassLoader"是不准确的简化；真正的闸门是 `LayoutInflater.setFilter`，只放行带 `@RemoteView` 注解的 framework 类（注解 `@hide` 且非 `@Inherited`，所以子类也不行）。自定义 View、AndroidX（含 ConstraintLayout）都过不了这道过滤器；交互只能走 PendingIntent。

**为什么这么限制**：宿主是 system uid 的特权进程，允许任意自定义 View 就等于允许 App 把代码注入 SystemUI/Launcher 执行（安全），崩了还会拖垮整个系统 UI（稳定性）；且宿主回放重建视图时你的进程可能已死，视图必须是纯数据、可重建的。信任边界在于**字节码来源**：framework 类编译时用 SDK 的 stub jar（不用 gradle 声明、不打进 APK），运行时由系统镜像 boot classpath 提供，App 无法篡改；AndroidX 虽是官方库，但打包在各 App 自己的 APK 里，可被同名伪造、被 R8 改写、版本碎片化，宿主无法验证，所以永远进不了白名单。需要跨进程嵌任意 UI 时，正路是 `SurfaceControlViewHost`（API 30+）：渲染留在自己进程，只把 Surface 交给宿主合成。





1. **资源能加载，类不能**：宿主会通过 `createPackageContext` 拿到你 App 的资源上下文，所以你的 layout XML、drawable、string 都能正常引用——不能用的只是"类"。这也解释了为什么报错通常是 `InflateException` / "Problem loading widget"，而不是资源找不到。





#### 应用一：在通知栏（Notification）中使用

```java
// 1.创建NotificationChannel（Android 8.0+ 必须，建议在Application初始化时调用）
String channelId = "custom_channel";
NotificationManager manager = (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    NotificationChannel channel = new NotificationChannel(
            channelId, "自定义通知", NotificationManager.IMPORTANCE_DEFAULT);
    manager.createNotificationChannel(channel);
}

// 2.构造RemoteViews并设置内容与点击事件
RemoteViews collapsedViews = new RemoteViews(getPackageName(), R.layout.notification_collapsed);
collapsedViews.setTextViewText(R.id.tv_title, "正在播放音乐");
collapsedViews.setImageViewResource(R.id.iv_icon, R.drawable.ic_music);

Intent clickIntent = new Intent(this, PlayerActivity.class);
PendingIntent pendingIntent = PendingIntent.getActivity(
        this, 0, clickIntent,
        PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE
);
collapsedViews.setOnClickPendingIntent(R.id.btn_play, pendingIntent);

// 3.构建Notification（使用NotificationCompat+DecoratedCustomViewStyle）
Notification notification = new NotificationCompat.Builder(this, channelId)
        .setSmallIcon(R.drawable.ic_small_icon) // 必须设置小图标
        .setStyle(new NotificationCompat.DecoratedCustomViewStyle())
        .setCustomContentView(collapsedViews)
        // 可选：展开后的大视图
        // .setCustomBigContentView(expandedViews)
        .setAutoCancel(true)
        .build();

manager.notify(1001, notification);
```

#### 应用二：在桌面小组件（AppWidget）中使用

AppWidgetProvider 的本质是一个 BroadcastReceiver，系统通过广播通知小组件的生命周期变化。

实现步骤：

1）定义布局：`res/layout/widget_demo.xml`（仅使用受支持的控件）。

2）定义配置信息：`res/xml/widget_demo_info.xml`

```xml
<appwidget-provider xmlns:android="http://schemas.android.com/apk/res/android"
    android:minWidth="110dp"
    android:minHeight="40dp"
    android:targetCellWidth="2"
    android:targetCellHeight="1"
    android:updatePeriodMillis="86400000"
    android:initialLayout="@layout/widget_demo"
    android:previewLayout="@layout/widget_demo"
    android:resizeMode="horizontal|vertical"
    android:widgetCategory="home_screen" />
```

> 注：`targetCellWidth/Height` 和 `previewLayout` 为 Android 12+ 推荐属性；`updatePeriodMillis` 最小间隔为 30 分钟，高频更新需结合 `WorkManager` 或主动触发。

3）实现 AppWidgetProvider

```java
public class DemoWidgetProvider extends AppWidgetProvider {

    public static final String ACTION_CLICK = "com.example.widget.ACTION_CLICK";

    @Override
    public void onUpdate(Context context, AppWidgetManager appWidgetManager, int[] appWidgetIds) {
        for (int appWidgetId : appWidgetIds) {
            updateWidget(context, appWidgetManager, appWidgetId, "初始文本");
        }
    }

    @Override
    public void onReceive(Context context, Intent intent) {
        super.onReceive(context, intent); // ⚠️ 必须保留，父类会分发 onUpdate/onDeleted 等回调
        if (ACTION_CLICK.equals(intent.getAction())) {
            int appWidgetId = intent.getIntExtra(
                    AppWidgetManager.EXTRA_APPWIDGET_ID, AppWidgetManager.INVALID_APPWIDGET_ID);
            if (appWidgetId != AppWidgetManager.INVALID_APPWIDGET_ID) {
                AppWidgetManager manager = AppWidgetManager.getInstance(context);
                updateWidget(context, manager, appWidgetId, "已点击更新");
            }
        }
    }

    private void updateWidget(Context context, AppWidgetManager manager, int widgetId, String text) {
        RemoteViews views = new RemoteViews(context.getPackageName(), R.layout.widget_demo);
        views.setTextViewText(R.id.tv_widget, text);

        // 显式广播（Android 8.0+ 隐式广播受限，务必指定 Component / Class）
        Intent intent = new Intent(context, DemoWidgetProvider.class);
        intent.setAction(ACTION_CLICK);
        intent.putExtra(AppWidgetManager.EXTRA_APPWIDGET_ID, widgetId);

        PendingIntent pi = PendingIntent.getBroadcast(
                context, widgetId, intent,
                PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE
        );
        views.setOnClickPendingIntent(R.id.tv_widget, pi);

        manager.updateAppWidget(widgetId, views);
    }
}
```

4）在 AndroidManifest.xml 中注册

```xml
<!-- Android 12+ 包含 intent-filter 必须显式声明 android:exported="true" -->
<receiver
    android:name=".DemoWidgetProvider"
    android:exported="true">
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
    </intent-filter>
    <meta-data
        android:name="android.appwidget.provider"
        android:resource="@xml/widget_demo_info" />
</receiver>
```

### AppWidgetProvider 核心回调

* `onEnabled`：第一个该类型小组件添加到桌面时调用。
* `onUpdate`：每次添加小组件或到达 `updatePeriodMillis` 周期时调用。
* `onDeleted`：每删除一个小组件实例时调用。
* `onDisabled`：最后一个该类型小组件被删除时调用。
* `onReceive`：广播入口，父类内部根据 `Action` 分发到上面四个方法。

---

## 5. PendingIntent 核心机制（高频考点）

`Intent` 表示**立刻发生**的意图，`PendingIntent` 表示**在未来某个时刻、以当前 App 的身份和权限**去执行某个意图。

### 5.1 创建方式

* `PendingIntent.getActivity(...)`
* `PendingIntent.getService(...)` / `getForegroundService(...)`（Android 8.0+）
* `PendingIntent.getBroadcast(...)`

### 5.2 匹配规则（如何判断两个 PendingIntent 相同？）

两个 `PendingIntent` 被判定为相同的充要条件：

1. **`requestCode` 相同**；
2. **内部的 `Intent` 相同**（`ComponentName` 和 `intent-filter` 相同，即 Action、Data、Type、Class、Categories 相同）。

> ⚠️ **关键坑点**：`Intent` 中的 **`Extras` 不参与匹配！** 如果只改了 `putExtra` 的值但 `requestCode` 一样，系统会认为它们是同一个 `PendingIntent`。

### 5.3 常用 Flag

* **`FLAG_UPDATE_CURRENT`**（最常用）：若已存在相同的 `PendingIntent`，则复用它，但**更新其内部的 `Extras`**。
* **`FLAG_CANCEL_CURRENT`**：若已存在，先取消旧的，再创建新的（旧的会失效）。
* **`FLAG_ONE_SHOT`**：只能触发一次，触发后自动取消。
* **`FLAG_NO_CREATE`**：若不存在则不创建，直接返回 `null`（较少用）。
* **Android 12+ 必选可变性 Flag**：
  * **`FLAG_IMMUTABLE`**：不可变，**默认首选**，防止接收方篡改 Intent。
  * **`FLAG_MUTABLE`**：可变，仅在通知直接回复（Inline Reply）、集合小组件 `setPendingIntentTemplate` 等需要系统填充数据（`fillInIntent`）时使用。

---

## 6. RemoteViews 内部机制（核心原理）

### 6.1 为什么不能直接跨进程操作 View？

如果把 View 的每个 `setText()`、`setImage()` 都做成 Binder 接口，一次界面更新可能触发几十次 IPC 通信，性能极差且代码极其臃肿。

### 6.2 核心设计：Action（命令模式）+ 反射

`RemoteViews` 内部维护了一个 `ArrayList<Action> mActions` 列表：

1. **记录指令（App 进程）**：
   调用 `setTextViewText()`、`setImageViewResource()` 等方法时，**不会立刻更新 View**，而是封装成一个实现了 `Parcelable` 的 `Action` 对象（如 `ReflectionAction`、`BitmapReflectionAction` 等）添加到 `mActions` 中。
2. **打包传输（Binder IPC）**：
   调用 `NotificationManager.notify()` 或 `AppWidgetManager.updateAppWidget()` 时，将 `RemoteViews`（携带布局 ID、包名/ApplicationInfo、`mActions` 列表）**一次性**通过 Binder 传给系统服务，再转发给宿主进程（`SystemUI` / `Launcher`）。
3. **加载并执行（宿主进程）**：
   * **首次加载调用 `apply(context, parent)`**：通过 `ApplicationInfo` 创建跨包 `Context` 并 `LayoutInflater.inflate()` 出布局，然后调用 `performApply()` 遍历 `mActions`，依次执行 `action.apply(view, root, handler)`。
   * **增量更新调用 `reapply(context, view)`**：不重新 inflate 布局，只遍历执行 `mActions` 来刷新已有 View。
4. **反射更新**：
   `ReflectionAction.apply()` 内部根据 View ID 找到目标 View，通过**反射**调用对应方法（目标 View 的方法必须带有 `@RemotableViewMethod` 注解才允许被调用）。

### 6.3 列表型控件的点击事件优化

给 `ListView` / `GridView` 的每个 Item 单独设置 `setOnClickPendingIntent` 既不被允许，开销也极大。标准做法是：

1. 给列表整体设置模板：`remoteViews.setPendingIntentTemplate(R.id.list_view, templatePendingIntent)`（注意 Android 12+ 此处模板需用 `FLAG_MUTABLE`）。
2. 在每个 Item 中只设置差异数据：`itemViews.setOnClickFillInIntent(R.id.item_root, fillInIntent)`。
3. （Android 12+ 补充）简单列表可直接用 `RemoteViews.RemoteCollectionItems` + `setRemoteAdapter(id, items)`，不再强制手写 `RemoteViewsService`。

---

## 7. 实战避坑清单

1. **谨防 `TransactionTooLargeException`**：
   Binder 缓冲区上限为 **1MB**（且同进程共享）。调用 `setImageViewBitmap()` 传入大图极易崩溃，务必先采样压缩，或优先使用 `setImageViewResource()` / `setImageViewUri()`。
2. **状态覆盖问题**：
   每次 `new RemoteViews(...)` 并 `updateAppWidget()` 时，都是全量覆盖视图状态；没重新设置的控件会退回 XML 默认状态（若需局部增量更新，可用 `partiallyUpdateAppWidget()`）。