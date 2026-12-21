<p align="center">
  <img src="icon.png" width="128" alt="HelloKarte">
</p>

# HelloKarte

把鼠标移到屏幕顶边停一下，所有窗口就从顶部滑出来，点一张卡片直接切过去。

HelloKarte 是一个 macOS 窗口切换工具：指针碰到屏幕顶边停留约 0.2 秒，顶部滑出一排当前桌面（Space）的窗口卡片（最近使用的在中间），点选窗口立即提到最前。

## 下载

| 方式 | 链接 |
| --- | --- |
| 最新版直接下载 | [HelloKarte.zip](https://github.com/kevinzhoudyy/HelloKarte-releases/releases/latest/download/HelloKarte.zip) |
| 全部版本 | [Releases](https://github.com/kevinzhoudyy/HelloKarte-releases/releases) |

## 系统要求

- Apple Silicon（M1 / M2 / M3 / M4 及更新芯片）或 Intel Mac
- macOS 14 Sonoma 或更高版本
- 需要授予「辅助功能」与「屏幕录制」两项权限

## 安装步骤

1. 下载 `HelloKarte.zip` 并解压，得到 `HelloKarte.app`
2. 把 `HelloKarte.app` 拖进「应用程序」文件夹
3. 首次双击会被系统拦截（本应用暂未做 Apple 公证）：打开 **系统设置 → 隐私与安全性**，在页面下方找到 HelloKarte 的提示，点 **仍要打开**，再确认一次即可
4. 按提示到 **系统设置 → 隐私与安全性 → 辅助功能 / 屏幕录制** 打开两项权限（也可从面板右上角齿轮 → 偏好设置中打开）
5. 权限授予后重启 HelloKarte（面板右上角电源按钮退出，再重新打开 App）

## 怎么用

- **呼出面板**：把鼠标移到屏幕顶边（刘海左右两侧），停留约 0.2 秒
- **切换窗口**：点击卡片，对应窗口立刻提到最前
- **翻看更多窗口**：两指左右滑动，或鼠标纵向滚轮左右滚动
- **关闭单个窗口**：悬停卡片后点右下角 ×、鼠标中键点击，或在卡片上悬停后快速上滑到屏幕顶部
- **关闭全部窗口**：面板右上角关闭全部按钮；对话框里勾选「同时退出这些 App」可连同 App 一起退出
- **调整面板大小**：鼠标移到面板下边缘，按住上下拖动；松手后自动记住
- **退出 HelloKarte**：面板右上角电源按钮

## 权限说明

- **辅助功能**：枚举窗口、激活窗口、发送关闭窗口操作
- **屏幕录制**：生成窗口缩略图

HelloKarte 不联网，所有窗口信息只在本机处理，不收集、不上传任何数据。

## 已知限制

- 未做 Apple 开发者公证，首次打开需按上面的步骤手动放行
- Intel 版本尚未在 Intel 真机上实测，如遇问题欢迎反馈
- 仅显示当前屏幕、当前 Space 的窗口
- 应用处于早期版本，欢迎反馈问题

## 更新记录

### v0.1.2（2026-12-21）

- 新增支持 Intel Mac：提供 Apple Silicon 与 Intel 通用二进制版本

### v0.1.1（2026-12-21）

- 修复「全部关闭」：某个 App 无响应时会卡住流程、导致其余 App 没被关掉
- 选「同时退出这些 App」后并发向所有 App 发退出请求，单个 App 无响应不再拖住其余 App；超时未退出则兜底关窗口，退出完成后补删残留卡片

### v0.1.0（2026-12-21）

- 首个公开版本：顶边呼出窗口卡片面板、最近使用居中、卡片关闭、全部关闭、面板下拉缩放、首次启动自动弹出引导

## 问题反馈

- 在本仓库 [Issues](https://github.com/kevinzhoudyy/HelloKarte-releases/issues) 提问题或建议
- 也可以在小红书私信我

## 许可

见 [LICENSE](LICENSE)：免费下载和安装使用，禁止商业用途、修改和再分发。
