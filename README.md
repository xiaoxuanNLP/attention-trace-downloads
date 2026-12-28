# 1　AttentionTrace 阅读改稿插件

[下载 Chrome 预览版 0.11.1](https://github.com/xiaoxuanNLP/attention-trace-downloads/releases/download/v0.11.1-preview/attention-trace-unpacked-v0.11.1-preview.zip) · [版本说明和校验文件](https://github.com/xiaoxuanNLP/attention-trace-downloads/releases/tag/v0.11.1-preview) · [历史版本](https://github.com/xiaoxuanNLP/attention-trace-downloads/releases)

读完一篇长文，想把自己反复核对的内容提前讲清楚，可以在工作台补入完整原稿，核对阅读线索，再决定怎么调整讲解顺序。也可以关闭鼠标线索，比较两种建议。

## 1.1　安装和升级

1. 下载 `attention-trace-unpacked-v0.11.1-preview.zip` 并解压。GitHub 自动生成的 **Source code** 压缩包只包含下载仓库文件，不能用来安装扩展。
2. 使用 Chrome 116 或更新版本，打开 `chrome://extensions` 并开启开发者模式。
3. 点击「加载已解压的扩展程序」，选择解压后含 `manifest.json` 的 **extension** 文件夹。
4. 刷新要阅读的网页，点击工具栏里的 AttentionTrace 图标，选择「开始记录」。

升级前请停止记录并保存需要的报告，备份原扩展目录。把新版 `extension` 中的文件放到原先加载的目录，确认 `manifest.json` 仍在原路径，点击扩展卡片上的「重新加载」，再刷新网页。请勿卸载扩展或清空浏览器数据，以免丢失本地历史。

## 1.2　第一次使用

- **边读边看。** 左侧紫色波峰显示鼠标在段落中的相对停留时长，橙点表示移到别段后又返回。热图在无法可靠定位时会隐藏对应热斑。
- **重组整篇。** 点「停止并审阅」，勾选要带入工作台的片段。只有前台累计可见满 5 秒的段落会进入审阅。要改全文，请先「补入完整原稿」，核对段落、引用和链接，再按章重排或交给 Codex。页面片段可能缺少上下文。
- **写下一篇。** 可仅参考这次阅读。线索不足或新材料不匹配时，工作台跳过推荐。发送前可以核对输入，也可以取消参考。

# 2　数据范围和限制

记录、审阅和按章重排在本机完成。当前页面没有记录时，工作台可恢复本次 Chrome 会话内最近一次暂存的片段，最长 6 小时，可手动清除。导出报告、复制输入或发送给 Codex 前，请核对其中的文本。可选的 macOS 本机助手需要 Python 3 和已登录的 Codex CLI。操作细节见压缩包里的《使用说明》。

鼠标停留、回顶或折返无法证明理解程度或偏好。跨域框架、Canvas、动态加载和虚拟列表可能造成采集缺失。请核对改稿中的事实和限定，个性化效果仍在验证。

本仓库仅发布运行安装包及校验文件。包内保留合成演示、公开研究样例、第三方许可证和署名，不附带个人阅读报告或私人文稿。

## 2.1　校验安装包

从本版发布页下载 `SHA256SUMS.txt`，与安装包放在同一目录。macOS 上可在该目录执行 `shasum -a 256 -c SHA256SUMS.txt`。

```text
a974f3f4ac3ffe6bb9ecbfe8e3fd62fa29ad5469bf13b3a86a11b6831ffe1405  attention-trace-unpacked-v0.11.1-preview.zip
```
