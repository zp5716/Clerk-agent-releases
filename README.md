# Clerk agent — 安装包

给内部同事用的 ERP 操作助手：用中文说事，它去查单、建单、改数据，顺带处理 Word / Excel / PPT / PDF。

**源码在私密仓库，这里只放安装包和更新清单。**

## 安装

1. 打开 [最新版 Release](https://github.com/zp5716/Clerk-agent-releases/releases/latest)
2. 下载 `Clerk-<版本>.zip`（约 145 MB）
3. 解压到一个固定位置，例如 `D:\Programs\Clerk`（别放桌面，别放临时目录）
4. 双击文件夹里的 `Clerk.exe`

启动后窗口里就是聊天界面，左边是会话列表。

## 首次配置（只做一次）

点左下角 **设置**：

| 页面 | 要填什么 |
|---|---|
| 模型 | 服务地址（例如 `https://api.deepseek.com/v1`）+ API Key，然后点「拉取模型」选一个 |
| 关于 | 更新源填 `zp5716/Clerk-agent-releases`，以后就能一键更新 |

API Key 用 Windows 系统加密存在本机，**只绑定当前 Windows 账号**，换电脑要重填。

## 数据在哪

```
%LOCALAPPDATA%\Clerk\
├─ data.db        对话记录、配置（密钥已加密）
├─ workspace\     它生成/你上传的文档
├─ skills\        自建技能
└─ logs\          日志（保留 7 天）
```

重新解压新版本**不会**影响这个目录，数据不会丢。

## 更新

设置 → 关于 → 检查更新 → 下载 → 安装并重启。程序会自己退出、替换文件、重新启动。

## 可能遇到

**杀毒软件拦**

程序没有代码签名，Windows Defender / 360 / 火绒可能报「未知程序」。加到信任列表或允许运行即可。

**打不开、提示端口占用**

8712 端口被别的程序占了。关掉那个程序，或者任务管理器里结束 `clerk-server.exe` 再启动。

**模型报 401 / 404**

401 是 API Key 不对，404 是服务地址不对。回设置里改。

## 反馈

有问题把现象发我，日志在 `%LOCALAPPDATA%\Clerk\logs\clerk.log`。
