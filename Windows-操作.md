# 解決 Windows 認證管理員開啟錯誤

Credential Manager 服務可能未能開啟

# Git Credential Helper

因為最新版 Git client 在安裝時, 允許使用者使用認證管理員登陸使用者的帳號密碼權限, 若安裝時未能勾選避開 Git Credential Manager 的選項, 可以去除 .gitconfig 中的 

<pre>
[credential]
	helper = manager
</pre>

並且加上

<pre>
[core]
    askpass =
</pre>

免去 OpenSSH 跳出 credential 對話框的功能

參考資料: https://stackoverflow.com/questions/37182847/how-to-disable-git-credential-manager-for-windows

# 刪除 github.com 認證

控制台 -> 使用者帳號和家庭安全 -> 認證管理員 -> 一般認證 將 git:https://github.com 認證從保存庫移除