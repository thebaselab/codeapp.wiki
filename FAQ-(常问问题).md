### 问：什么是服务器端代码执行，我们在哪里托管服务器？

答：服务器端执行允许用户以多种编程语言运行简单程序。我们的服务器托管在谷歌云平台上，基于一个名为[judge0]的开源项目（https://github.com/judge0/judge0）。我们不会存储或访问您的代码。

它伴随着应用程序的购买，因为我们认为每月订阅模式不适合开发工具的性质或与其他现有服务竞争。尽管如此，我们正在将应用程序的重点从远程执行转移到本地执行。目前，您可以在本地运行Python、Node.js、PHP、C、C++代码。我们正在为Java等更多语言添加本地支持。

### 问：代码应用程序中有哪些键盘快捷键？

答：编辑器在桌面上使用Visual Studio Code共享大多数键盘快捷键：https://code.visualstudio.com/shortcuts/keyboard-shortcuts-macos.pdf

对于代码应用程序特定的快捷方式，按住`Command`查看列表。

---

## Python & Node.js

### 问：我最喜欢的NPM/Python模块不起作用！

答：许多NPM/Python模块包含安装时需要编译的本机组件。由于iOS的限制，无法安装这些模块。此外，一些模块仅支持桌面环境，因为一些API在iOS上不可用。但是，如果您希望支持特定模块，您可创建Issue。

## 版本控制

### 问：我无法克隆私有存储库或将更改推送到我的存储库

答：您需要在“设置”>版本控制>身份验证”中设置凭据。在许多情况下，

您需要使用个人访问令牌，而不是常规密码。有关GitHub，请参阅https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token

## PHP

### 问：我的PHP代码没有在网络预览中运行！

答：默认的Web预览仅提供静态文档，不运行PHP代码。要运行本地PHP开发服务器，请在终端中运行“php -S localhost:8000”，并在Safari或其他浏览器中访问localhost:8000。