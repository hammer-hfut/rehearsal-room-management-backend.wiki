为了方便后续的应用管理，建议先安装 Scoop，再用 Scoop 安装 git。

## 安装 Scoop

打开 Windows PowerShell（建议先在 Microsoft Store 中安装 Windows Terminal，再通过 Windows Terminal 打开 Windows Powershell），执行：

> [!IMPORTANT]
> 由于在一般情况下，我们所处地区对于 GitHub 的访问十分的不稳定，所以在执行下面的脚本前，记得将其中 `http://<ip:port>` 改成你的代理设置。
> 
> 如，对于默认情况下的 Clash For Windows 设置而言，应该改为 `http://127.0.0.1:7890` 。实际的具体情况要根据你的系统代理的端口设置决定。
> 
> 如果你可以不需要代理稳定访问 GitHub（比如你本人不在中国大陆地区），那么将下方脚本中的 `-Proxy 'http://<ip:port>'` 部分删除。

```ps1
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh -Proxy 'http://<ip:port>' | Invoke-Expression
```

## 安装 git

在 Windows Powershell 中执行：

```ps1
scoop install git
```
