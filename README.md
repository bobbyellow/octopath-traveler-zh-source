# 八方旅人 RP Duo Companion 中文源码

这是基于 Eden Duo Companions 中 OCTOPATH TRAVELER companion 的中文适配源码，面向 RP Duo Lite Plus 的 1280×960 下屏布局。

## 上游与署名

- 上游项目：[igawa6/eden-duo-companions](https://github.com/igawa6/eden-duo-companions)
- 原版插件 https://github.com/igawa6/eden-duo-companions/releases/tag/octopath-traveler-1.0.0
- 对应版本OCTOPATH TRAVELER (010057D006492000), update 1.0.5 (v327680), English.
- 上游 OCTOPATH TRAVELER companion 贡献者：**GeigeeTech**（按上游 README 的 contributor 标注）
- Eden Duo 运行时/SDK：[igawa6/eden-duo](https://github.com/igawa6/eden-duo)
- 本包保留上游 GPL-3.0-or-later 源码许可证及第三方字体许可证。发布衍生版本时请继续保留上述署名和许可证文件，并明确标注自己新增的修改。

## 本分支改动

- 中文界面文字、简体中文字形回退和中文游戏文本表自动探测。
- 4:3 / 1280×960 布局适配及中英文文本宽度处理。
- 保留原模块的地图、队伍、装备、技能、物品、章节、触控操作和 helper 逻辑。
- 内嵌 Droid Sans Fallback 中文字体子集，子集化与字形分析方法见 `references/font-subsetting.md`。
- 原生模块仅含 android-arm64-v8a（RP Duo 平台）；打包工具仍支持按需附加 linux-x86_64。

## 目录

- `native/modules/`：模块源文件及第三方头文件。
- `native/helper/ot1_guest_helper.S`：游戏内 helper 汇编源文件。
- `packages/OctopathTraveler/`：模块清单、补丁数据和包说明。
- `tools/`：Android 编译和 package 构建脚本。
- `references/`：字体子集化等构建参考资料。

## 构建

Android 构建需要 Android NDK r28b、Python 3，以及 Eden Duo 源码 checkout（提供 `src/` 和 `externals/bc_decoder/`）。在本目录执行：

```bash
ANDROID_NDK=/path/to/android-ndk-r28b \
  bash tools/octopath-traveler/build_android.sh /path/to/eden-duo /path/to/output 1.0.0-b
```

上游运行时仓库和该 companion 源码分别维护；不要把游戏 ROM、PAK、存档或提取出的游戏资源提交到 GitHub。模块在运行时从用户自己的游戏读取资源。

## 许可证

本项目源代码按 `LICENSE` 中的 GPL-3.0-or-later 发布。内置 Droid Sans Fallback 字体子集的 Apache-2.0 许可见 `native/modules/OT1_ZH_FONT_LICENSE.txt`；打包字体的许可副本位于 package 的 `dualscreen/LICENSES/`。

效果图
<img width="1920" height="2040" alt="Screenshot_20261230-001" src="https://github.com/user-attachments/assets/66f2714b-ced2-43aa-95c0-0ab107ab3ac4" />
<img width="1920" height="2040" alt="Screenshot_20261230-002" src="https://github.com/user-attachments/assets/0bbe8890-6d1d-483c-abbe-1f13b7b47462" />
