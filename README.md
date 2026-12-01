# Kan-desktop-shell

Omarchy desktop shell is a tasteful Linux desktop shell by DHH. Read more at [omarchy.org](https://omarchy.org).

This project(Kan-desktop-shell) is the customized desktop shell in Kan-Linux, based on DHH's omarchy desktop shell.

在分析/调研了GNOME, KDE, xfce, lxqt, noctalia, Dux shell, Pop!_OS Comisc, Deepin DDE, Omarchy desktop shell等不同Linux 桌面后,  我们最终选择了Omarchy desktop shell 作为 当前 Kan-Linux的默认桌面.

主要原因如下:

- 有品味

- 与传统发行版的桌面截然不同的用户体验

- 易于裁剪(高度可裁剪)

主要风险:

- 与quickshell 高度绑定, 上游quickshell自2026-10-22日以来已经停止更新 (可能因为quickshell核心作者已经是Omarchy Linux核心成员),因而无法得到与Omarchy Linux完全一致的UX体验.


Omarchy desktop shell的UI/UX设计对传统Linux桌面是很好的启发:到底什么样的交互设计才是更好的交互设计?传统桌面发行版千篇一律的风格尤其是高度模仿Windows的UI/UX风格就一定好吗?


本项目为完全开源项目,便于在Kan-Linux中修改,测试.

欢迎Rust, C++, UI/UX专家加入本项目,借鉴Omarchy desktop shell的设计理念,打造100%自有知识产权的kan-desktop-shell.




## The Omarchy Manual

The manual lives in [`manual/`](manual/), which is its authoritative source.

- [Welcome to Omarchy!](manual/01-welcome-to-omarchy.md)

**The Basics**

- [Getting Started](manual/02-getting-started.md)
- [Coming From Mac or Windows](manual/03-coming-from-mac-or-windows.md)
- [Navigation](manual/04-navigation.md)
- [The top bar](manual/05-the-top-bar.md)
- [Themes](manual/06-themes.md)
- [Hotkeys](manual/07-hotkeys.md)
- [Unified Clipboard & History](manual/08-unified-clipboard-history.md)
- [Reminders](manual/09-reminders.md)
- [Notices](manual/10-notices.md)
- [Text Extraction & Dictation](manual/11-text-extraction-dictation.md)
- [Screenshots & Recording](manual/12-screenshots-recording.md)
- [Toggles, idle & screensaver](manual/13-toggles-idle-screensaver.md)
- [Omarchy CLI](manual/14-omarchy-cli.md)

**The Applications**

- [Terminal](manual/15-terminal.md)
- [Neovim](manual/16-neovim.md)
- [AI](manual/17-ai.md)
- [Development Tools](manual/18-development-tools.md)
- [Shell Tools](manual/19-shell-tools.md)
- [Shell Functions](manual/20-shell-functions.md)
- [TUIs](manual/21-tuis.md)
- [GUIs](manual/22-guis.md)
- [Browsers](manual/23-browsers.md)
- [Commercial apps/services](manual/24-commercial-apps-services.md)
- [Web Apps](manual/25-web-apps.md)
- [Gaming](manual/26-gaming.md)
- [Filling out PDFs](manual/27-filling-out-pdfs.md)
- [Windows VM](manual/28-windows-vm.md)
- [Other Packages](manual/29-other-packages.md)

**Configuration**

- [Updates](manual/30-updates.md)
- [Dotfiles](manual/31-dotfiles.md)
- [Shell plugins](manual/32-shell-plugins.md)
- [Monitors](manual/33-monitors.md)
- [Keyboard, Mouse, Trackpad](manual/34-keyboard-mouse-trackpad.md)
- [Networking](manual/35-networking.md)
- [System sleep](manual/36-system-sleep.md)
- [Hardware authentication](manual/37-hardware-authentication.md)
- [Fonts](manual/38-fonts.md)
- [Backgrounds](manual/39-backgrounds.md)
- [Prompt](manual/40-prompt.md)
- [Branding](manual/41-branding.md)
- [Common tweaks](manual/42-common-tweaks.md)
- [Making your own theme](manual/43-making-your-own-theme.md)

**The Rest**

- [Mac support](manual/44-mac-support.md)
- [Troubleshooting](manual/45-troubleshooting.md)
- [FAQ](manual/46-faq.md)
- [System snapshots](manual/47-system-snapshots.md)
- [Security](manual/48-security.md)
- [Omarchy on...](manual/49-omarchy-on.md)
- [Dual Boot Install](manual/50-dual-boot-install.md)
- [Unattended Installs](manual/51-unattended-installs.md)

## License

Omarchy desktop shell is released under the [MIT License](https://opensource.org/licenses/MIT).
