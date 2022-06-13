CentOS Linux 是源自於 Red Hat Enterprise Linux（RHEL）的 Linux 發行版，它與 RHEL 有相同的原始碼來源，對於要求高度穩定性的伺服器而言，可以使用 CentOS 來替代商業版的 Red Hat Enterprise Linux。

CentOS 與 RHEL 的主要差異在於 CentOS 不包含封閉原始碼的軟體，並且將不能自由使用的商標移除，除此之外兩者非常接近，都可以使用 Fedora EPEL 來補足本身沒有收的軟體。

以下是 CentOS 的安裝步驟。

STEP 1

首先從 [CentOS 的官方網站](https://www.centos.org/)下載最新的 CentOS 7 ISO 影像檔，並燒錄成安裝光碟。

STEP 2

使用安裝光碟開機，選擇第一個「Install CentOS 7」，如果想要先檢查光碟有無損壞，可以選擇第二個「Test this media & install CentOS 7」。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-01.png)

CentOS 7 安裝光碟開機畫面

STEP 3

選擇安裝用的語言。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-04.png)

選擇語言

STEP 4

接著調整各種設定，使用滑鼠點選即可進入調整。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-05.png)

安裝摘要

STEP 5

這是日期與時間的設定。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-06.png)

日期與時間

STEP 6

這是鍵盤配置的設定，右方可以進行測試。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-07.png)

鍵盤配置

STEP 7

這是安全性的相關設定。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-08.png)

安全性的相關設定

STEP 8

這是安裝來源的設定。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-09.png)

安裝來源

STEP 9

這是軟體選擇的設定，左邊的選單可以選擇安裝類型，右方則是細部的選項。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-11.png)

軟體選擇

STEP 10

這是安裝目的地的設定，設定要安裝的硬碟。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-12.png)

安裝目的地

STEP 11

這是 Kdump 的設定。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-13.png)

Kdump 設定

STEP 12

這是網路與主機名稱的設定。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-15.png)

網路與主機名稱

STEP 13

所有的設定都調整好之後，就可以點選「開始安裝」。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-16.png)

安裝摘要

STEP 14

進行安裝的同時，要設定 root 密碼，並建立帳戶。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-17.png)

用戶設定

STEP 15

這是設定 root 密碼的畫面。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-18.png)

設定 root 密碼

STEP 16

這是建立使用者的畫面。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-19.png)

建立使用者

STEP 17

root 密碼與使用者帳號都建立好之後，就等待至安裝過程結束。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-20.png)

用戶設定

STEP 18

安裝完成後，點選「重新開機」。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-21.png)

安裝完成

STEP 19

進入開機選單，選擇第一個 CentOS Linux 選項。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-22.png)

CentOS 開機選單

STEP 20

CentOS 安裝完成第一次開機的時候，會出現 License information (License not accepted) 這樣的訊息：

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-23.png)

CentOS 訊息

首先請輸入 1，按下 Enter 鍵。

STEP 21

接著會出現 License information，接著輸入 2（I accept the license agreement），然後按下 Enter 鍵。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-25.png)

CentOS 訊息

STEP 22

接著輸入 c，然後按下 Enter 鍵。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-26.png)

CentOS 訊息

STEP 23

再輸入一次 c，然後按下 Enter 鍵，這樣就會繼續開機的程序了。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-27.png)

CentOS 訊息

STEP 24
開機完成後，進入登入畫面，輸入剛剛設定的帳號與密碼登入系統。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-28.png)

CentOS 登入畫面

STEP 25

登入之後，就可以看到 CentOS 7 的桌面環境。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-34.png)

CentOS 7 桌面環境

如果試選則中文語系的話，預設就有酷音輸入法可以用。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-35.png)

CentOS 7 中文輸入

這是桌面的切換介面。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-37.png)

CentOS 7 桌面環境

STEP 26

剛裝好的 Linux 系統記得要先更新一下，確保所有的系統套件保持最新的狀態。

![](https://blog.gtwang.org/wp-content/uploads/2016/02/install-centos-7-38.png)

更新 CentOS Linux 系統套件

以上就是 CentOS 7 Linux 系統的安裝過程。