笔记#2

.NET Framework是个大的框架，可以理解为开发环境。ASP.NET算是.NET Framework中的一部分，主要是负责Web应用部分。ASP.NET在IIS服务器端运行，IIS包括日常的会用到的HTTPS, FTP和SMTP等服务。IIS管理ASP.NET中程序的运行。

C#则是开发用到的编程语言。

MVC代表Model-View-Controller，是一种architecture pattern。

Model负责程序的算法和功能，View则是把结果展现给用户。在ASP.NET MVC中，View通常会和HTML语句结合来呈现结果。Controller可以算是用户控制程序的方式。

用户通过Controller向Model传达指令，再由Model部分计算，最后通过View显示出来。
