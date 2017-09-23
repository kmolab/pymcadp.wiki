目前要使用 Github 上的 https://github.com/kmolab/pymcadp 的倉儲, 在 2017Fall 所打造的<a href="http://service.mde.tw/public/python2017fall_36.7z">近端可攜隨身系統</a>上, 以 git clone https://github.com/kmolab/pymcadp.git 複製到近端.

而這個包含 .git 目錄的倉儲將會作為 https://mde1a1.kmol.info/pymcadp Fossil SCM 近端工作目錄中的主要內容.

為了讓 Fossil SCM 的 pymcadp.fossil 與 Github 上的 pymcadp 倉儲保持同步, Fossil SCM 倉儲必須 ignore .git 目錄 中的所有內容, 而 Github 則必須 ignore _FOSSIL_

# 建立 Fossil SCM 多倉儲伺服器上的 pymcadp.fossil

在近端使用 Xming 工具目錄中的 putty 登入到遠端 mde1a1 伺服器, 然後進入存放多 Fossil SCM 倉儲的目錄, 然後以

fossil init pymcadp.fossil

就可以建立 Fossil SCM 倉儲, 且系統會提示管理者與管理者密碼, 完成後, 必須將此倉儲 fossil clone 到近端.

接著以 fossil open 開啟 Fossil SCM 倉儲後, 將 git clone 自 Github pymcadp 倉儲的內容放入 pymcadp.fossil 所對應的工作目錄中.

完成兩端互相 ignore 的檔案與目錄後, 分別推送到 Fossil SCM 倉儲伺服器與 Github 後, 再透過設定在 Github 倉儲中增加 gh-pages 分支, 並以 settings 將內定分支設為 gh-pages 後, 在近端以 git pull 更新資料, 之後即可在同一組工作目錄改版後, 分別以 fossil 與 git 執行提交推送流程, 讓兩端改版資料保持同步.

所完成的投影片與網誌:

# Fossil SCM 端

pymcadp 投影片: https://mde1a1.kmol.info/pymcadp/doc/trunk/index.html

pymcadp 網誌: https://mde1a1.kmol.info/pymcadp/doc/trunk/blog/

# Github Pages 端

pymcadp 投影片: https://kmolab.github.io/pymcadp/

pymcadp 網誌: https://kmolab.github.io/pymcadp/blog/

# 在近端建立可以與 Github 及 Fossil SCM 同步的倉儲

必須分別從 Github 及  Fossil SCM 遠端倉儲 clone 後, 在近端合併.

因為從 Github 倉儲 clone 時, 沒有 Fossil SCM 倉儲的版本資料, 反之亦然.

兩個近端倉儲合而為一時, 才會同時有 .git 與 _FOSSIL_, 且必須再建立 .gitignore 與 .fossil-settings/ignore-glob 等兩端所需的 ignore 設定檔案.

.gitignore 內容為:

<pre>
# Byte-compiled / optimized / DLL files
__pycache__/
*.py[cod]
_FOSSIL_
.slckout
.fossil-settings/
</pre>

而 .fossil-settings/ignore-glob 檔案內容則為:

<pre>
*/.git/*, */__pycache__/*, */*.pyc
</pre>