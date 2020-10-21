## 權限設定
Q.發生讀取權限問題時，處理指令(chown 改變檔案擁有者、chmod 改變檔案的權限  R：讀權限)

	 [群組]:[擁有者]
*  chown -R $USER:www-data public
*  chown -R $USER:www-data storage
*  chown -R $USER:www-data bootstrap/cache
 
*  chmod -R 775 public
*  chmod -R 775 storage
*  chmod -R 775 bootstrap/cache

## 資料夾
* 刪除資料夾 `rm -f <dir>`
* 印出目前工作目錄 (print work directory) `pwd`
* 移動進入資料夾 cd <Path>

## 其他
* 查詢關鍵字 `php -i | grep "php-fpm"`


* 查詢ubuntu版本 `lsb_release -a `
* root身分登入時, 更新套件  `apt update`
* 非root身分登入時, 更新套件 `sudo apt update`

* 安裝套件、例如: composer、nginx ` apt-get install <packageName>`



