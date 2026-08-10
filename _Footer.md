## 3.3 WSL2 + Ubuntu 安装
## &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;WSL2（Windows Subsystem for Linux 2）是微软提供的Linux兼容环境，使Windows系统能够运行Linux发行版。本项目使用WSL2作为Linux开发环境，为后续Docker容器运行以及项目开发提供基础环境。
## &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;在安装WSL之前，在windows的控制面板中找到“程序与功能”，启用两个功能“虚拟机平台”和“适用于linux的windows系统”
## 安装WSL2，在cmd中输入：
```bash
wsl --install
```

## 安装好后打开cmd输入;
```bash
wsl -l -v
``` 
## 显示：
```text
NAME            STATE       VERSION

Ubuntu          Running     2
```
## 说明Ubuntu已经运行在WSL2环境