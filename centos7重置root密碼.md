# 在linux中修改密碼
在root許可權下你無需知道原密碼，root可以強制修改一般使用者密碼

操作為：
```html
su root
passwd user
Changing password for user root.
New password:
Retype new password:
passwd: Authentication token manipulation error
```
![](https://img-blog.csdnimg.cn/20210108204049629.png)

## 當你忘了root密碼
方法一：1.重啟系統使用 ↑ 和 ↓ 將選擇行設定為第一行（背景高亮即為選中），按下鍵盤上的 e ，進入編輯模式

![](https://img-blog.csdnimg.cn/20210108204531922.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3l1bGVpdTk=,size_16,color_FFFFFF,t_70)

將游標一直移動到 LANG=en_US.UTF-8 後面，空格，再追加 init=/bin/sh 。這裡特別注意，需要寫在UTF-8後，保持在同一行，並注意空格。由於螢幕太小，會自動新增\換行，這個是正常的。

![](https://img-blog.csdnimg.cn/20210108205150772.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3l1bGVpdTk=,size_16,color_FFFFFF,t_70)


按下ctrl+x執行修改進入引導介面
掛載根目錄
```html
mount -o remount, rw /
passwd root
```
如果想要看到自己的密碼可以輸入：echo redhat |passwd --stdin root（或者直接打passwd）
最後結果如圖

![](https://img-blog.csdnimg.cn/20210108205733541.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3l1bGVpdTk=,size_16,color_FFFFFF,t_70)

退出操作介面之前記得更新系統資訊（如果開了selinux）
命令是：touch /.authorelabel
最後重啟系統
```html

```c

exec /sbin/init 
或
exec /sbin/reboot
 
```
方法二：還是進入幫助介面

![](https://img-blog.csdnimg.cn/202101082105494.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3l1bGVpdTk=,size_16,color_FFFFFF,t_70)

在initrd 前輸入rd.break
ctrl+x
mount |grep sysroot //檢視sysroot許可權
mount -o remount,rw /sysroot/ //修改ro許可權為rw
mount |grep sysroot //再次檢視
chroot /sysroot //修改許可權
echo redhat |passwd --stdin root（直接打passwd也可以）
touch /.autorelabel 過載修改
exit
reboot
