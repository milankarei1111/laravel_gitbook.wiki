[如何修改virtualBox下Ubuntu的虛擬記憶體](https://www.itread01.com/content/1549165507.html)

1. 關閉virtualBox
2. 進入virtualBox的安裝目錄（），找到VBoxManage.exe，切換資料夾 `cd C:\Program Files\Oracle\VirtualBox`
3. 切換到D盤（cmd下鍵入：d，回車），然後逐級進入到安裝目錄（cmd下鍵入：cd 檔名，回車）
4. cmd下鍵入：`vboxmanage list vms` 檢視virtualBox中系統的名稱，查UUID
5. cmd下鍵入：`vboxmanage showvminfo 71a077e4-fa0d-42d2-95f6-16b62bb31886 `，檢視系統的資訊（注意區分系統名稱的大小寫，否則會找不到），顯示記憶體memory size
6. 修改記憶體 `vboxmanage.exe modifyvm 71a077e4-fa0d-42d2-95f6-16b62bb31886 --memory 64000`
7. 再次查詢系統的資訊 `vboxmanage showvminfo 71a077e4-fa0d-42d2-95f6-16b62bb31886` 
