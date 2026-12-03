# click checky

![click checky icon](resources/icons/app.png)

一个轻量的 Windows 桌面便签工具：汇率换算、世界时钟、客户跟进和待办提醒放在同一张小卡片里。

不用安装 Python，下载 Release 里的便携版压缩包，解压后双击 `click checky.exe` 即可运行。

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4)

![Python](https://img.shields.io/badge/python-3.10%2B-3776AB)

![License](https://img.shields.io/badge/license-MIT-green)

> English summary: click checky is a portable Windows sticky-note widget with live USD/CNY conversion, a world clock, customer follow-up history, and todo reminders. Built with Python and PySide6.

---

## 功能

### 桌面便签

- 半透明圆角便签，不占任务栏，常驻系统托盘。
- 可拖动、可调整宽高、透明度与底色。
- 标题可双击修改，最多两行、35 字。
- 单击便签打开完整功能窗口。

### 内置使用说明

- 说明文本直接编译进程序，不依赖任何外部文件。
- 完整窗口右上角有 **使用说明** 按钮，托盘菜单里也有同名入口。
- 说明窗口支持关键字查找、导出为 TXT，换电脑或只拿到 exe 也能查阅。

### 汇率换算

- 便签内直接输入金额实时换算。
- 点击汇率行或方向按钮切换 `USD → CNY` / `CNY → USD`。
- 后台每 10 分钟自动刷新，主源失败时自动切换备用源。
- 可在设置页整体隐藏汇率区域。

### 世界时钟

- 内置 251 个全球城市/地区，自动处理夏令时。
- 输入中文城市、英文地区名或 IANA 时区即可自动查找。
- 勾选后显示在便签上，可随时增减。

### 客户跟进

- 默认每 3 天提醒一次，可按客户单独设置周期。
- 新增/编辑客户时可直接填写“最新跟进进度”。
- 每次进度都会追加保存，不覆盖历史记录。
- 双击客户行可逐条查看全部跟进历史。
- 便签始终显示客户跟进情况，双击直接进入跟进页面。

### 待办事项

- 便签输入框快速新增，支持从剪贴板粘贴。
- 自动识别“13:30 开会”“下午一点半开会”“明天下午3点见客户”等表达。
- 提前提醒可选 1 小时到 5 分钟，每 5 分钟一档。
- 到点弹出置顶提醒窗，并发送托盘消息兜底。
- 待办按“截止时间 + 事件名称”自动排序。

> 个人微信群没有官方消息同步 API，因此暂不支持自动读取群消息。可使用“粘贴新增”把复制的微信消息快速转成待办。

---

## 下载与运行

1. 打开仓库右侧的 **Releases**。
2. 下载 `click-checky-windows.zip`。
3. 解压到任意文件夹。
4. 双击 `click checky.exe`。

首次运行时 Windows 可能弹出安全提示，选择“更多信息 → 仍要运行”。

> 请先解压再运行，不要直接在压缩包里双击 exe。

### 快捷键

| 操作     | 快捷键              |
| ------ | ---------------- |
| 便签置顶   | `Ctrl + Alt + E` |
| 便签沉回桌面 | `Ctrl + Alt + R` |

也可以在“设置”页手动置顶或沉底。

查阅完整说明：完整窗口右上角 **使用说明**，或右键托盘图标 →“使用说明”。

---

## 数据与隐私

所有个人数据只保存在本机：

```text
%APPDATA%\CurrencyTimeTool\
```

| 文件               | 内容                   |
| ---------------- | -------------------- |
| `settings.json`  | 便签位置、颜色、透明度、勾选城市、标题等 |
| `customers.json` | 客户资料、最新进度、完整跟进历史     |
| `todos.json`     | 待办事项与提醒状态            |

程序不会上传个人数据。联网只用于获取公开汇率数据：

- `open.er-api.com`
- `api.frankfurter.app`

换电脑时复制整个 `CurrencyTimeTool` 文件夹即可保留数据。

---

## 从源码运行

环境要求：Windows 10/11、Python 3.10+。

```bat
git clone https://github.com/<your-github-username>/click-checky.git
cd click-checky
python -m pip install -r requirements.txt
python main.py
```

---

## 打包便携版

安装 PyInstaller：

```bat
python -m pip install -r requirements-dev.txt
```

执行：

```bat
build_portable.bat
```

或者手动运行：

```bat
python -m PyInstaller --onefile --windowed --name "click checky" ^
  --icon "resources\icons\app.ico" ^
  --add-data "resources\icons\app.ico;resources\icons" ^
  --add-data "resources\icons\app.png;resources\icons" ^
  --collect-data tzdata main.py
```

产物位于：

```text
dist\click checky.exe
```

---

## GitHub Actions 自动发布

仓库已包含：

```text
.github/workflows/build-release.yml
```

工作流会在以下场景运行：

- 推送到 `main` 分支：构建并上传 Windows 便携包 Artifact。
- 推送 `v*` 标签：自动创建 GitHub Release，并附带 `click-checky-windows.zip`。
- 支持在 Actions 页面手动触发。

发布新版本：

```bat
git tag v1.0.0
git push origin v1.0.0
```

---

## 上传到 GitHub

先在 GitHub 新建一个空仓库，例如 `click-checky`，不要勾选自动生成 README。

在本目录打开终端，把 `<your-github-username>` 换成你的用户名：

```bat
git init -b main
git add .
git commit -m "Initial commit: click checky v1.0.0"
git remote add origin https://github.com/<your-github-username>/click-checky.git
git push -u origin main
```

之后打标签即可自动生成 Release：

```bat
git tag v1.0.0
git push origin v1.0.0
```

建议在仓库 **Settings → General → Topics** 添加：

```text
windows desktop-widget pyside6 currency-converter world-clock todo customer-followup sticky-notes portable
```

---

## 项目结构

```text
click-checky/
├─ .github/
│  ├─ workflows/build-release.yml
│  └─ ISSUE_TEMPLATE/bug_report.yml
├─ resources/icons/          # 应用图标
├─ ui/                       # 便签、主窗口、各功能标签页
├─ api_client.py             # 汇率接口与备用源
├─ autostart.py              # 开机自启
├─ config.py                 # 常量、251 个城市时区
├─ customer_store.py         # 客户与跟进历史
├─ help_text.py              # 内置使用说明文案（窗口与 TXT 同源）
├─ main.py                   # 程序入口
├─ time_parser.py            # 中文时间表达解析
├─ timezone_helper.py        # 时区与夏令时
├─ todo_store.py             # 待办与提醒
├─ build_portable.bat        # 本地打包脚本
├─ requirements.txt
└─ requirements-dev.txt
```

---

## 已知限制

- 仅支持 Windows。
- 汇率来自免费公开接口，极端情况下可能暂时不可用。
- 个人微信群没有官方同步接口，无法自动读取群消息。
- 单文件 exe 可能被杀毒软件误报，可加入白名单。

---

## 贡献

欢迎提交 Issue 和 Pull Request。

- 提交问题前请先搜索是否已有相同 Issue。
- Pull Request 请保持改动聚焦，并说明测试方式。
- 不要提交 `%APPDATA%\CurrencyTimeTool` 中的个人数据或任何密钥。

详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## License

[MIT](LICENSE)

关键词：Windows 桌面便签、汇率换算、世界时钟、客户跟进、待办提醒、PySide6、portable desktop widget、currency converter、world clock、todo reminder。
