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

---
## 3.4 Docker Desktop安装
## 下载地址 https://docs.docker.com/desktop/setup/install/windows-install/
## （1）安装好后在桌面打开docker，选择accept，使用自己的GitHub账号登录
## （2）登陆成功后，检查Docker Desktop是否启用了WSL2后端，点击左侧general，下拉确认WSL 2勾选
## （3）点击左上角的设置（setting）图标，点击左侧resource，点击wsl integration，“enable”和“Ubuntu”两个选项都勾选
## （4）点击左下角“Apply & Restart”重启docker

## 测试docker是否配置成功
## 打开cmd输入
```bash
wsl -l
```
## 返回
```text
NAME                   STATE      VERSION
* Ubuntu                 Running    2
docker-desktop         Running    2
```
## 则说明docker配置成功

---
## 3.5 Go语言环境
## 下载地址 https://go.dev/dl/
## 验证安装时打开cmd，输入：
```bash
go version
```
## 返回版本信息则安装成功
---
## 3.6 VS Code 开发环境配置
## 在vscode中搜索并安装“dev containers”和“remote development”插件
## remote development插件作用是使代码编辑工具vscode与WSL ubuntu，doker连接起来，使代码在linux环境中运行。VS Code只是编辑工具，真正运行代码的是Docker容器。Dev container插件是让 VS Code 进入 Docker 容器内部开发的工具。
---
## 至此，开发环境搭建完成。后续开发人员按照本文档完成环境配置后，即可进入项目进行开发。