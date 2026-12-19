# assoc_list

面板事件：读取关联启动清单与每项是否存在（文件或目录，macOS 的 `.app` 为目录），返回 `{status, platform, items:[{name,path,icon,enabled,exists}]}`；`platform` 为当前系统名（如 `windows` / `macos` / `linux` / `android`），供页面适配文案；`icon` 由引擎 `$程序信息$` 返回的图标原始字节经 `$B64编码` 拼成 data URI，取不到为空串。
