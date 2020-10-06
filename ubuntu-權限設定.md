### #  Q.發生讀取權限問題時，處理指令(chown 改變檔案擁有者、chmod 改變檔案的權限  R：讀權限)

	 [群組]:[擁有者]
*  chown -R $USER:www-data public
*  chown -R $USER:www-data storage
*  chown -R $USER:www-data bootstrap/cache
 
*  chmod -R 775 public
*  chmod -R 775 storage
*  chmod -R 775 bootstrap/cache

* 刪除資料夾 `rm -f <dir>`
* 查詢關鍵字 `php -i | grep "php-fpm"`