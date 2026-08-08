# 1.项目开发环境介绍
### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;本项目中，Windows作为基础操作系统，负责运行开发工具；WSL2提供Linux内核支持，使Windows能够运行Linux环境；Ubuntu作为主要开发环境，负责执行Linux相关命令；Docker负责创建和管理开发容器，将Go环境以及项目依赖统一封装；VS Code通过Dev Containers插件连接Docker容器，使开发者可以直接在容器内部进行代码编写、调试和运行。整个环境搭建的目标是让所有开发成员拥有一致的开发环境，避免由于操作系统、软件版本、依赖环境不同导致项目无法运行的问题。同时，通过容器化技术将项目运行所需的软件环境进行统一管理，使开发环境更加接近实际服务器环境，提高项目开发和部署的稳定性。
# 2.环境整体架构
```mermaid
flowchart TD

A[Windows电脑]

A --> B[VS Code]
A --> C[GitHub Desktop]

B -->|Remote WSL| D[WSL2 Ubuntu子系统]

C --> E[GitHub远程仓库]

D --> F[Go语言开发环境]
D --> G[Docker容器引擎]

G --> H[Go Development Container]

B -->|Dev Containers| H

H --> I[项目代码运行环境]
```
# 3.环境配置流程
## 3.1 Git安装流程

本项目使用Git作为底层版本控制工具，使所有成员能够按照统一的流程进行代码提交、更新和协作。


### 下载地址 https://git-scm.com/downloads
选择：Git for Windows / x64 Setup

安装过程中大部分保持默认。

## 需要修改的选项：

### 默认编辑器

选择：

```
Use Visual Studio Code as Git's default editor
```

原因：

让 Git 默认使用 VS Code 编辑提交信息。


---

### PATH配置

选择：

```
Git from the command line and also from 3rd-party software
```

原因：

允许：

- CMD
- VS Code Terminal
- 第三方工具

直接调用 Git 命令。


---

## Git安装验证

打开 CMD：

输入：

```bash
git --version
```

正常返回：

```text
git version x.x.x
```

表示安装成功。


---

##  3.2 GitHub Desktop安装
### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;在团队开发过程中，Git负责底层版本控制逻辑，而GitHub Desktop在Git基础上提供更加直观的操作界面。开发人员可以通过图形界面完成代码提交（Commit）、代码同步（Push/Pull）、分支创建以及仓库管理等操作。
### 下载地址 https://desktop.github.com/


---