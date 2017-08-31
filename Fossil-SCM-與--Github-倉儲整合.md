目前要使用 Github 上的 https://github.com/kmolab/pymcadp 的倉儲, 在 2017Fall 所打造的<a href="http://service.mde.tw/public/python2017fall_36.7z">近端可攜隨身系統</a>上, 以 git clone https://github.com/kmolab/pymcadp.git 複製到近端.

而這個包含 .git 目錄的倉儲將會作為 https://mde1a1.kmol.info/pymcadp Fossil SCM 近端工作目錄中的主要內容.

為了讓 Fossil SCM 的 pymcadp.fossil 與 Github 上的 pymcadp 倉儲保持同步, Fossil SCM 倉儲必須 ignore .git 目錄 中的所有內容, 而 Github 則必須 ignore _FOSSIL_

# 建立 Fossil SCM 多倉儲伺服器上的 pymcadp.fossil

在近端使用 Xming 工具目錄中的 putty 登入到遠端 mde1a1 伺服器, 然後進入存放多 Fossil SCM 倉儲的目錄, 然後以

fossil init pymcadp.fossil

就可以建立 Fossil SCM 倉儲, 且系統會提示管理者與管理者密碼, 完成後, 必須將此倉儲 fossil clone 到近端.