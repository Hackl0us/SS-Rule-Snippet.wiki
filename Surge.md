# 导语
1. Surge 的懒人规则下载完毕后**不能**直接使用，必须要手动配置**策略**和**策略组**段落才能正常连接使用。具体的配置方法可以参考：

* 原配置文件，完整复制两段的配置
* 询问服务提供商，或下载服务商提供的配置文件，摘取两段配置
* 根据 [Surge 配置手册](https://manual.nssurge.com/policy/proxy.html)提供指导手动填写

2. 对于 Surge Legacy（原 Surge 2）来说，并不具有 Surge 3 主要卖点功能『出站模式』切换。但是我写了一个配置文件弥补了这个功能的缺失。导入规则和配置的方法与下面教程一致，该配置文件的 URL 为：`https://raw.githubusercontent.com/Hackl0us/SS-Rule-Snippet/master/LAZY_RULES/Surge/Surge%20Legacy%20Global.conf`。

3. 对于 Surge 3 来说，懒人规则涉及到一些需要内购才能解锁使用的高级功能，例如 URL-Rewrite, MITM 等，免费版本可能会导致部分功能无法使用。

# Surge 3
1. 启动 Surge 3，点击左上角的 Default 默认配置区域。
![](http://ok9svak43.bkt.clouddn.com/FrKMUwds6dFjddJl2xIaFF4QZv7s.PNG)
2. 在弹出的菜单中，找到『导入』一栏，点击『从 URL 下载配置』，在弹出的窗口中，将内容替换为懒人规则的 URL：`https://raw.githubusercontent.com/Hackl0us/SS-Rule-Snippet/master/LAZY_RULES/Surge/Surge%203.conf`。
![](http://ok9svak43.bkt.clouddn.com/Fpa16EtiqvVX-Gge9lPHrqfNemrO.JPG)
3. 点击『好的』按钮后，等待下载完成。在上方『配置』一栏，点击并选择名为`Surge`的配置，成功选择后，右侧会出现 ✔️ 。
![](http://ok9svak43.bkt.clouddn.com/FiMm1n8VQhYwnBCrIVAWGknr5dYT.PNG)
4. 此时规则并不能正常工作，选择下面菜单中的『在文本模式中编辑』，并根据导语内容的提示，手工修改`[Proxy]`和`[Proxy Group]` 两段，完成服务器的配置。
![](http://ok9svak43.bkt.clouddn.com/Fqb84wziQb-5RSC71Z5cjAvDwcx4.JPG)
5. 成功配置后，回到首页。在『出站模式』选择『规则模式』，开启 Rewrite 功能，最后点击右上角的『启动』按钮。
![](http://ok9svak43.bkt.clouddn.com/Fn1ZCfMCCUBNEMg83BBF6cA5ZmoG.PNG)

# Surge 2
1. 启动 Surge Legacy，点击下方菜单栏『配置』，然后点击左上角按钮方框按钮，弹出策略选择菜单。
![](http://ok9svak43.bkt.clouddn.com/FoDJrGr8mChbOEwRqBb2XxN5Zq7I.PNG)
2. 在弹出的菜单中，找到『导入』一栏，点击『从 URL 下载配置』，在弹出的窗口中，将内容替换为懒人规则的 URL：`https://raw.githubusercontent.com/Hackl0us/SS-Rule-Snippet/master/LAZY_RULES/Surge/Surge%202.conf`。
![](http://ok9svak43.bkt.clouddn.com/FhlbQGtT7GjdGJAc4VV5OQT4sDZJ.PNG)
3. 点击『好的』按钮后，等待下载完成。在上方『配置』一栏，默认自动勾选`Surge`的配置，左侧出现 ✔️ ，点击右上角的完成。
![](http://ok9svak43.bkt.clouddn.com/FjAgNdXo8z731n0upaVgW-_q6Es1.PNG)
4. 此时规则并不能正常工作，选择下面菜单中的『在文本模式中编辑』，并根据导语内容的提示，手工修改`[Proxy]`和`[Proxy Group]` 两段，完成服务器的配置。
![](http://ok9svak43.bkt.clouddn.com/FmncvMq3kT5ADyPS5z2u8-oS6E1P.JPG)
5. 成功配置后，配置文件下方会显示你配置的策略或策略组。点击选择合适的服务器后，点击下方菜单栏的『开关』回到首页，点击开关按钮，启动代理。
![](http://ok9svak43.bkt.clouddn.com/FlUDWnW_M3FaLFBm1nSWDBb2CwnV.JPG)

# Surge for macOS
1. 运行 Surge for macOS，点击状态栏的灰色状态 Surge 图标，在弹出的菜单中选择『配置』。
![](http://ok9svak43.bkt.clouddn.com/Fjn5zwxB3Rmfwz0_Ry-yvPQ-JfSP.png)
2. 在弹出的窗口中，点击左侧菜单中的『配置式』按钮，在右侧可以看到列出的默认配置文件。点击上方的『在 Finder 中找到配置』，系统会弹出 Finder 窗口，定位到 Surge 配置文件的路径下。
![](http://ok9svak43.bkt.clouddn.com/Fp3YGvrEH-igV2FzayioodvrMIp5.png)
3. 下载懒人规则，大致有 2 种方法：
* 使用下载工具，粘贴地址: 
    * Surge 2: `https://raw.githubusercontent.com/Hackl0us/SS-Rule-Snippet/master/LAZY_RULES/Surge/Surge%202.conf`
    * Surge 3: `https://raw.githubusercontent.com/Hackl0us/SS-Rule-Snippet/master/LAZY_RULES/Surge/Surge%203.conf`
成功下载后，将文件拖入当前 Finder 窗口，Surge 会自动读取。
* 如果系统没有下载工具，可直接用浏览器访问[这里](https://raw.githubusercontent.com/Hackl0us/SS-Rule-Snippet/master/LAZY_RULES/Surge.conf)，同时按下键盘 `Command` + `A` 全选，然后复制全文，在纯文本环境中粘贴所有内容。最终文件命名为`Surge.conf`，最后将文件保存到弹出 Finder 窗口所对应的路径下。
![](http://ok9svak43.bkt.clouddn.com/FmHcKFqxCXkRSkMhYNTz8uUw_Fuf.png)
4. 此时规则并不能正常工作，需要使用文本编辑器（如`TextEdit`）或代码编辑器（如 `Sublime Text`） 等工具，根据导语内容的提示，手工修改`[Proxy]`和`[Proxy Group]` 两段，完成服务器的配置。最后保存文件。
![](http://ok9svak43.bkt.clouddn.com/FkNuXXcLvadmCgnUW0mtMx352fMM.png)
5. 完成配置后，可以在 Surge 面板中看到新的名字为『Surge』的配置，双击来应用该配置，左侧出现 ✔️ 表示成功切换。
![](http://ok9svak43.bkt.clouddn.com/FmEPjH0A2MKRpoj1VVd-fcTq5fkK.png)
6. 点击状态栏上方的灰色状态 Surge 图标，弹出的菜单中，选择你配置的代理服务器。然后勾选『设置为系统代理』，此时 Surge 图标由灰色变为深色。此时代理成功开启，即可正常使用。
![](http://ok9svak43.bkt.clouddn.com/Fr09WTkjr0i-0vG0aibZ9j7UAXMC.png)