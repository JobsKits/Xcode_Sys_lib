# 📱iOS模拟器（过期）配件下载

![Platform MacOS](https://img.shields.io/badge/platform-MacOS-2563eb) ![Tool Xcode](https://img.shields.io/badge/tool-Xcode-0369a1)

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#%E5%89%8D%E8%A8%80)
- [一、修复入口与确认](#jobs-toc-heading-2)
- [二、终端配色保护](#jobs-toc-heading-3)

</details>
<!-- jobs-toc:end -->

---

## 🔥 <span id="前言">前言</span>

> 当前总行数：9（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

* 修复新版本**Xcode**缺失`libarclite`引发的各种错误

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">一、修复入口与确认 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

* 打开 [修复 libarclite 脚本](<./【MacOS】💉修复新版本Xcode缺失 libarclite.command>) 后会显示 Xcode 目标目录。输入全大写 `YES` 确认，区分大小写。空回车、其它输入和输入结束均取消。确认后才创建本轮临时目录并下载，安装到 Xcode 工具链时需要 sudo。

## <span id="jobs-toc-heading-3" data-jobs-toc="v2">二、终端配色保护 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

独立运行时，在支持完整保存与恢复配色的交互终端中临时使用黑底白字及统一强调色；正常结束、失败或可捕获中断后恢复进入前的配色，不修改终端全局偏好或 Shell 启动配置。不支持完整保护、无交互终端、`NO_COLOR`、既有纯文本模式和 Sourcetree 场景不切换配色，并沿用纯文本输出约定。强制终止（如 `kill -9`）无法由脚本自身保证恢复，请使用运行时显示的独立恢复入口。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>
