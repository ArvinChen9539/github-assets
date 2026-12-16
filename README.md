# 开源项目验证资料

## [Jian #5 · Windows 彩色 Emoji 渲染修复](https://github.com/ZSeven-W/jian/pull/5)

下图使用 Segoe UI Emoji 实测，字号 18 px，行距 24 px，等比例放大 3 倍。从左到右为原版、修正轮廓后的结果和最终效果。

![三行符号从跨行重叠到各自对齐](jian/pr-5/emoji-layout.png)

下图对比 48 px 下的渐变和半透明细节。第一行使用 `b4fd233`，第二行使用 `7c2fafb`，第三行使用 Skia 144.1 作为参考。

![对比渐变、高光和透明度](jian/pr-5/emoji-color.png)

[下载逐项对比报告](https://raw.githubusercontent.com/ArvinChen9539/github-assets/main/jian/pr-5/emoji-report.zip)，解压后用浏览器打开 `jian-pr5-report.html`，可按表情、名称或编码搜索 1,400 个单码点字形，并切换 18 px 和 48 px。报告对比栅格器输出，未覆盖组合序列及桌面端界面。
