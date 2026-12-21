| IPC 方式                        | 入口组件          | 需要注册                     | 跨 App 需要 exported |
| ------------------------------- | ----------------- | ---------------------------- | -------------------- |
| Messenger / AIDL（bindService） | Service           | 是                           | 是                   |
| 启动对方 Activity 并传数据      | Activity          | 是                           | 是                   |
| BroadcastReceiver 收发广播      | BroadcastReceiver | 动态注册不需要；静态注册需要 | 是                   |
| ContentProvider                 | ContentProvider   | 是                           | 是                   |