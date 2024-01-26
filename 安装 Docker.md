> [!IMPORTANT]
> 本文仅面向操作系统使用 Windows 10 版本 2004 及更高版本（内部版本 19041 及更高版本）或 Windows 11 的用户，如果你的操作系统与本文不匹配，请自行找寻安装方法。

## 安装 WSL（Windows Subsystem for Linux）

**以管理员身份**打开 Windows Powershell（可以在开始菜单中的“搜索”中找到 Windows Powershell 后右键单击，并选择“以管理员身份运行”），运行命令：

```ps1
wsl --install
```

等待安装完成后，重启计算机。

> [!NOTE]
> 该操作除了会为你安装 WSL 以外，还会为你安装一个最新稳定版本的 Ubuntu 子系统。如果你不需要该系统，输入以下指令：
> 
> ```ps1
> wsl --unregister Ubuntu
> ```
>
> 以删除该 Linux 子系统。

## 安装 Docker Desktop for Windows

打开 [官方网站](https://docs.docker.com/desktop/install/windows-install/) ，点击页头的蓝色按钮 “Docker Desktop for Windows”，下载安装程序，并双击安装。

> [!IMPORTANT]
> 在安装时，一定一定一定要选择 “Use WSL 2 instead of Hyper-V” 选项！
