# Qoder 工作台配色（0.6.9）

将 Qoder CN 0.6.9 四套配色——**森林 Forest、薄荷 Mint、蜜蜂 Bee、羊皮纸 Parchment**——各含浅色/深色，映射到 DSH 的 132 个 `--dsw-alias-*` / `--dsw-specific-*` 令牌。

## 使用

- 展开左侧栏，在「新会话」下面会出现一行 **Qoder 配色** 的四个圆形色板；点击即可切换并记住选择（localStorage）。
- 明暗仍由 DSH 的「设置 → 通用设置 → 外观」控制；切到浅色时自动使用对应配色的浅色一档。
- 关闭插件即恢复 DSH 原生外观。

## 范围

- 配色层：每套 132 个 DSH 令牌，覆盖背景层次、卡片表面、文字层级、边框、主按钮与状态色、侧栏、代码块与 diff、滚动条等。
- 不复制 Qoder 的布局、侧栏结构、图片、图标或字体，不改 DSH 宿主偏好。
- 无 Host 服务、无网络请求、无凭据、无新配置项。

## 来源

- 本机 Qoder CN 0.6.9 `app.asar` 的 `out/renderer/assets/styles-qYRAPK9X.css`
- 语义色名交叉参考：[OddlyLabs/QoderDesign](https://github.com/OddlyLabs/QoderDesign)（0.6.9，非官方）
- 本仓库 `docs/DESIGN-NOTES.md` 记录了来源与映射边界。

非官方项目，与 Qoder 无关联；Qoder 名称与标志归其权利人。
