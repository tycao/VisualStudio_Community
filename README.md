# visual-studio-
手动安装 最新社区版本visual studio的详细步骤

---------------------------------------------

截至 **2026-12-24**，微软官网显示的最新社区版是 **Visual Studio Community 2026，版本 18.13.2**（2026-12-16 发布）。  
Visual Studio 2022（17.14.x）仍在维护，但不是最新主版本。下面是从零开始的**手动下载、手动安装**步骤，不需要 winget。

---

## 一、先确认电脑符合要求

| 项目 | Visual Studio 2026 Community 要求 |
|---|---|
| 操作系统 | 64 位 Windows 11（家庭版、专业版、企业版、教育版等，含 ARM64）或 Windows Server 2025 / 2022 / 2019 |
| 处理器 | x64 或 ARM64；建议四核及以上 |
| 内存 | 最低 4 GB；建议 16 GB，复杂项目建议 32 GB 以上 |
| 硬盘 | 典型安装约需 **20–50 GB** 可用空间，功能装得多会更大；建议预留 60–100 GB，并使用 SSD |
| 显示分辨率 | 最低 1366×768；建议 1920×1080 |
| 权限 | 安装和更新需要管理员权限 |
| 其他 | 需要联网下载组件；安装程序可能会自动安装 .NET Framework 4.8、WebView2 等依赖 |

> 注意：**微软 Visual Studio 2026 系统要求页面列出的受支持桌面系统从 Windows 11 开始，Windows 10 已不在支持列表中**。如果还在 Windows 10，建议先升级到 64 位 Windows 11，不建议在不受支持的系统上强行安装。  
> Windows 11 ARM64 可以安装，但 Python、C++ 移动开发等部分工作负荷在 ARM64 上不受支持。

---

## 二、从微软官网下载社区版引导程序

1. 打开微软官方下载页：  
   [https://visualstudio.microsoft.com/zh-hans/downloads/](https://visualstudio.microsoft.com/zh-hans/downloads/)

2. 找到 **Visual Studio Community 2026**，页面显示版本 **18.13.2**。

3. 点击 **“免费下载”**。

4. 浏览器会下载一个很小的在线引导程序，文件名通常为：  
   `vs_Community.exe`

   它目前约 6 MB，**不是完整 IDE**，完整组件会在安装过程中联网下载。

   微软官方直链为：  
   [https://aka.ms/vs/18/stable/vs_Community.exe](https://aka.ms/vs/18/stable/vs_Community.exe)

5. 可选：检查数字签名  
   右键下载的 `vs_Community.exe` → **属性** → **数字签名**，签名者应为 Microsoft Corporation，状态正常。  
   也可以在 PowerShell 中检查：

   ```powershell
   Get-AuthenticodeSignature "$env:USERPROFILE\Downloads\vs_Community.exe" |
       Format-List Status, SignerCertificate
   ```

   如果状态是 `Valid`，说明文件签名有效。不要使用第三方修改版、破解版或“绿色版”。

---

## 三、启动安装程序

1. 关闭正在运行的 Visual Studio 和安装程序。
2. 确保电脑接通电源、网络稳定，并最好先安装完 Windows 更新、重启一次。
3. 双击下载好的 `vs_Community.exe`。
4. 出现用户账户控制提示时，点击 **“是”**。
5. 阅读 Microsoft 许可条款和隐私声明，点击 **“继续”**。
6. 安装程序会先安装或更新 **Visual Studio Installer**。
7. 打开配置选择界面时：
   - 如果电脑上已有 Visual Studio 2022 或更高版本，安装程序会提示是否复制旧环境。
   - 如果是从零安装，选择 **“手动选择工作负荷和组件”/从头开始配置**。
   - 只有确实需要沿用旧环境时，才选择“迁移以前的配置”或“导入 .vsconfig”。

---

## 四、选择工作负荷（Workloads）

在 **“工作负荷”** 页面勾选自己需要的开发方向。每勾选一个，安装程序会估算所需磁盘空间；**不要全部勾选**。

常见选择：

| 你要做什么 | 通常选择的工作负荷 |
|---|---|
| C++ Windows 桌面程序、CMake、C++ 控制台程序 | **使用 C++ 的桌面开发** |
| C# WinForms、WPF、控制台程序 | **.NET 桌面开发** |
| Web、ASP.NET、Blazor、Web API | **ASP.NET 和 Web 开发** |
| Python 开发 | **Python 开发** |
| 移动或跨平台应用 | 在列表中查找 .NET MAUI、跨平台开发或移动开发相关项 |
| Unity 游戏开发 | **使用 Unity 的游戏开发** |

> 具体名称可能因安装程序版本略有差异，请以安装程序里显示的名称为准。  
> 不确定时，先只勾选你当前最需要的一项；以后可以随时打开 Visual Studio Installer → **修改**，再添加工作负荷。

### 可选：单个组件

切换到 **“单个组件”** 页：

- 只有需要额外 SDK、MSVC 工具集、特定 .NET SDK、Windows SDK 时才勾选。
- 不要凭感觉乱勾，否则安装体积会迅速变大。
- C++ 初学者一般直接选择 C++ 桌面开发工作负荷即可，其中会包含基础编译器、SDK 和调试器。

### 可选：语言包

切换到 **“语言包”** 页：

- 默认情况下，安装程序会尝试匹配 Windows 系统语言。
- 如果希望界面固定为中文，勾选 **中文（简体）**。
- 如果希望使用英文界面，也可以勾选 English。

---

## 五、设置安装位置（可选）

打开 **“安装位置”** 选项卡：

- **Visual Studio IDE**：建议放在系统盘的 SSD 上，速度快；第一次安装后如果移动位置需要卸载重装。
- **下载缓存**：可以放到其他空间较大的磁盘；如果取消“保留下载缓存”，安装后会删除临时下载文件。
- **共享组件、工具和 SDK**：可以指定到其他磁盘，但如果以前安装过 Visual Studio，这个路径可能显示为灰色，无法更改。
- 建议路径简短，尽量使用英文路径，避免过长的路径和特殊字符。

如果不确定，保持默认位置通常是最简单的做法。

---

## 六、开始安装并等待完成

1. 点击右下角的 **“安装”**。
2. 安装程序开始下载几十个组件，耗时可能从十几分钟到数小时不等，取决于工作负荷和网速。
3. 安装过程中：
   - 不要关闭安装程序；
   - 不要休眠或断电；
   - 某些组件可能再次弹出 UAC 提示，选择“是”；
   - 如果提示重启电脑，保存好工作并重启。
4. 安装完成后，通常会出现 **“启动”** 按钮。

> 下载量不等于引导程序的 6 MB；实际安装时可能下载数 GB 内容，并占用几十 GB 磁盘空间。

---

## 七、第一次启动和验证

1. 点击 **“启动”** 打开 Visual Studio。
2. 可以选择主题和开发设置，例如通用、C#、C++ 等。
3. 登录账户是**可选的**。Community 通常不强制登录；但如果以后提示你定期登录，按提示登录，避免使用中断。
4. 打开后进入起始窗口：
   - 选择 **“创建新项目”**；
   - 如果你安装了 C++ 工作负荷，选择 **控制台应用** 或 **空项目**；
   - 如果你安装了 .NET 工作负荷，选择 C# 控制台应用；
   - 新建项目后按 `F5` 或 `Ctrl + F5` 测试能否正常编译运行。
5. 查看版本：  
   **帮助 → 关于 Microsoft Visual Studio**，应显示 `18.13.2` 或更高版本。
6. 如果找不到项目模板，通常是没有安装对应工作负荷：打开 Visual Studio Installer → **修改** → 再勾选对应工作负荷。

---

## 八、以后如何添加组件、更新和修复

### 1. 添加工作负荷或组件

从开始菜单打开 **Visual Studio Installer**：

1. 在 **已安装** 页面找到 Visual Studio Community 2026；
2. 点击 **修改**；
3. 勾选新的工作负荷或单个组件；
4. 点击 **修改**，等待完成。

也可以在已打开的 Visual Studio 中使用：  
**工具 → 获取工具和功能**。

### 2. 更新 Visual Studio

打开 **Visual Studio Installer** → **更新** 选项卡 → 点击更新。

微软的服务策略要求社区版用户在 **180 天内更新到社区版的最新版本**，才能继续使用；建议平时保持自动更新，或每月手动检查一次。

### 3. 修复安装

如果 Visual Studio 打不开、模板缺失或组件损坏：

打开 Visual Studio Installer → 找到对应实例 → **更多** → **修复**。

---

## 九、可选：给无法联网的电脑做离线安装

如果目标电脑不能联网，可以在另一台能联网的电脑上下载离线布局：

1. 把 `vs_Community.exe` 放到一个目录，例如 `D:\VSLayout`；
2. 在 PowerShell 中进入该目录，执行：

   ```powershell
   .\vs_Community.exe --layout D:\VSLayout --lang zh-CN
   ```

   这会下载中文离线安装文件。完整布局可能至少需要 45 GB 甚至更多；可以通过官方文档中的 `--add <工作负荷ID>` 参数只下载需要的工作负荷。

3. 把整个 `D:\VSLayout` 文件夹复制到目标电脑；
4. 在目标电脑执行：

   ```powershell
   D:\VSLayout\vs_Community.exe
   ```

   如果需要确保安装时完全不访问网络，可以使用 `--noWeb`，并带上与创建布局时相同的工作负荷参数。

离线布局路径建议保持简短，安装过程中不要随意移动该文件夹。

---

## 十、常见问题

- **下载的 exe 只有 6 MB，是不是下错了？**  
  不是。它是在线引导程序，安装时会联网下载完整组件。

- **安装程序打不开、下载卡住或报网络错误？**  
  检查代理、防火墙和系统时间；确认 Windows 更新已完成；重启后再运行。如果仍然失败，打开 Visual Studio Installer → **报告问题**，或查看 `%TEMP%\vslogs.zip` 中的安装日志。

- **提示 WebView2 安装失败？**  
  Visual Studio 安装程序需要 WebView2。检查公司组策略或安全软件是否阻止了 WebView2 安装。

- **C 盘空间不足怎么办？**  
  在“安装位置”页把下载缓存移到其他盘；但部分共享组件和 SDK 可能仍会安装到系统盘。最稳妥的办法是先清理出足够的系统盘空间。

- **是否需要关闭杀毒软件？**  
  一般不需要。安装时杀毒软件可能让安装变慢，但不建议直接关闭系统安全防护。

---

### 官方参考链接

- [Visual Studio 官方下载页（中文）](https://visualstudio.microsoft.com/zh-hans/downloads/)
- [Visual Studio 2026 系统要求](https://learn.microsoft.com/zh-cn/visualstudio/releases/2026/vs-system-requirements)
- [安装 Visual Studio 官方步骤](https://learn.microsoft.com/zh-cn/visualstudio/install/install-visual-studio?view=visualstudio)
- [Visual Studio 2026 发行说明](https://learn.microsoft.com/zh-cn/visualstudio/releases/2026/release-notes)
- [Visual Studio 2026 发布历史](https://learn.microsoft.com/zh-cn/visualstudio/releases/2026/release-history)
- [Visual Studio 2026 产品生命周期和服务](https://learn.microsoft.com/zh-cn/visualstudio/releases/2026/servicing-vs)
- [选择安装位置](https://learn.microsoft.com/zh-cn/visualstudio/install/change-installation-locations?view=visualstudio)
- [排查安装和升级问题](https://learn.microsoft.com/zh-cn/visualstudio/install/troubleshooting-installation-issues?view=visualstudio)
- [创建离线安装布局](https://learn.microsoft.com/zh-cn/visualstudio/install/create-an-offline-installation-of-visual-studio?view=visualstudio)
