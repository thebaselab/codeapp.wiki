## Q: What is server-side code execution and where do we host our server?
A: Server-side execution allows users to run simple programs in a large variety of programming languages. The server is hosted on Google Cloud Platform and is based on an open source project called [judge0](https://github.com/judge0/judge0). Nothing is persisted and we don't store or access your code.

It comes with the purchase of the app as we don’t feel like a monthly subscription model suits the nature of development tools and competes with other existing services. That being said, we are shifting the focus of the app from remote to local execution. Currently, you can run Python and Node.js code locally. We are working on adding support for languages like C, C++ and Java.

## Q: What are the keyboard shortcuts available in Code App?
A: The editor shares most keyboard shortcuts with Visual Studio Code on desktop: https://code.visualstudio.com/shortcuts/keyboard-shortcuts-macos.pdf 

For Code App specific shortcuts, hold command to see the list.

## Q: My favourite NPM / Python module doesn't work!
A: Many NPM / Python modules contain native components that need to be compiled when installing. These modules cannot be installed due to iOS's limitation. In addition, some modules only support desktop environment. However, you may create an issue to let us know you want a specific module to run on the app.