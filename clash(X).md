# clash(X)

## 工具介绍
[clash](https://github.com/Dreamacro/clash) 是核心程序，没有图形化界面，但是兼容 Linux / macOS / Windows 三大平台。

[clashX](https://github.com/yichengchen/clashX) 是 clash 的图形化操作界面版本，内部集成 clash，仅可运行在 macOS 平台。

[clash_for_windows_pkg](https://github.com/Fndroid/clash_for_windows_pkg) 是 clash 的图形化操作界面版本，依赖于 clash 核心程序，二者要处于同一目录下。仅可运行在 Windows 平台。

[clash-dashboard](https://github.com/Dreamacro/clash-dashboard) 是适配于 clash 的图形化面板，目前仍在开发，尚未发布。

clashX `1.6.0+` 与 clash `0.8+` 配置文件可通用。

配置文件格式采用 `YAML`，弃用 `ini` 格式。

两款工具要求配置文件必须存放在 `$HOME/.config/config.yaml`

## 下载规则

### 准备工作
1. Windows 系统请暂时关闭 Windows Defender 的 “实时防护” 功能，否则他可能错误报告威胁，并阻止命令运行。
2. 请确保你的计算机能成功连接到互联网。 

### Windows

1. “开始” - “运行”（或按 `Win` + `R` 组合键），输入 `cmd` 后运行“命令提示符”。
2. 复制并执行以下命令：`mkdir %HOMEPATH%\.config\clash && cd /d %HOMEPATH%\.config\clash && certutil.exe -urlcache -split -f "https://raw.githubusercontent.com/Hackl0us/SS-Rule-Snippet/master/LAZY_RULES/clash.yaml" config.yaml && explorer .`
3. 在弹出的“资源管理器”窗口中，使用文本编辑工具编辑 `config.yaml` 配置文件即可。

### macOS
1. 运行 “终端” App。
2. 复制并执行以下命令：`mkdir -p $HOME/.config/clash/ && cd $HOME/.config/clash/ && sudo curl -o ./config.yaml https://raw.githubusercontent.com/Hackl0us/SS-Rule-Snippet/master/LAZY_RULES/clash.yaml -k -s && sudo chmod 775 ./config.yaml && open .`
3. 在弹出的“Finder”窗口中，使用文本编辑工具编辑 `config.yaml` 配置文件即可。

### Linux
1. 复制并执行以下命令：`mkdir -p $HOME/.config/clash/ && cd $HOME/.config/clash/ && sudo curl -o ./config.yaml https://raw.githubusercontent.com/Hackl0us/SS-Rule-Snippet/master/LAZY_RULES/clash.yaml -k -s && sudo chmod 775 ./config.yaml`
2. 使用 `nano` / `vim` / `gedit` 等类似工具编辑当前目录下 `config.yaml` 配置文件即可。

