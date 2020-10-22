## composer 安裝出現 Allowed memory size of 1610612736 bytes exhausted
1. 查詢 `php -r "echo ini_get('memory_limit').PHP_EOL;"` 印出目前為512M
2. 調整 /etc/php/7.2/cli/php.ini memory_limit 大小
3. 重啟 `service php7.2-fpm restart`

[參考解決](https://stackoverflow.com/questions/49212475/composer-require-runs-out-of-memory-php-fatal-error-allowed-memory-size-of-161)