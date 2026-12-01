# Kan-desktop-shell

在分析/调研了GNOME, KDE, xfce, lxqt, noctalia, Dux shell, Pop!_OS Comisc, Deepin DDE, Omarchy desktop shell等不同Linux 桌面后,  我们最终选择了[Omarchy desktop shell](https://github.com/omacom/omarchy) 作为 当前 Kan-Linux的默认桌面.

主要原因如下:

- 有品味

- 与传统发行版的桌面截然不同的用户体验

- 易于裁剪(高度可裁剪)

主要风险:

- 与quickshell 高度绑定, 上游quickshell自2026-10-22日以来已经停止更新 (可能因为quickshell核心作者已经是Omarchy Linux核心成员),因而无法得到与Omarchy Linux完全一致的UX体验.


Omarchy desktop shell的UI/UX设计对传统Linux桌面是很好的启发:到底什么样的交互设计才是更好的交互设计?传统桌面发行版千篇一律的风格尤其是高度模仿Windows的UI/UX风格就一定好吗?


本项目为完全开源项目,便于在Kan-Linux中修改,测试.

欢迎Rust, C++, UI/UX专家加入本项目,借鉴Omarchy desktop shell的设计理念,打造100%自有知识产权的kan-desktop-shell.

为了便于沟通,交流,本项目默认使用中文.

## Branches

- master
  https://github.com/kan-linux/kan-desktop-shell/tree/master, the default branch

- quattro

  https://github.com/kan-linux/kan-desktop-shell/tree/quattro, track upstream Omarchy desktop shell

- i18n-sync
  https://github.com/kan-linux/kan-desktop-shell/tree/i18n-sync, track upstream Omarchy desktop shell

- kan-v0.3.3
  https://github.com/kan-linux/kan-desktop-shell/tree/kan-v0.3.3, the released branch in Kan-Linux v0.3.3

- kan-v0.3.2
  https://github.com/kan-linux/kan-desktop-shell/tree/kan-v0.3.2, the released branch in Kan-Linux v0.3.2
  
## License

Omarchy desktop shell is a tasteful Linux desktop shell by DHH. Read more at [omarchy.org](https://omarchy.org).Omarchy desktop shell is released under the [MIT License](https://opensource.org/licenses/MIT). 

Kan-desktop-shell is released under the [MIT License](https://github.com/kan-linux/kan/blob/master/LICENSE)
