## 1. Cài đặt Xdebug
`sudo apt-get install php-xdebug`

Tiếp theo là ghi nội dung cấu hình php vào file php-info.txt rồi copy chúng vào ô input trên [trang Xdebug](https://xdebug.org/wizard.php) Bằng lệnh sau
`php -i > php-info.txt`
Copy paste nội dung vào trang chủ
Làm theo hướng dẫn của nó để cài Xdebug
Mở file `/etc/php/7.3/apache2/` và thêm dòng sau: 

```
[xdebug]
xdebug.remote_port=9090
xdebug.remote_enable=1
xdebug.remote_autostart=1
zend_extension = /usr/lib/php/20180731/xdebug.so
```
Lưu ý là đặt `xdebug.remote_port` sao cho ko bị đụng.
## 2. Cài PHP Xdebug extension
- Cài VScode extension: felixfbecker.php-debug
## 3. Sử dụng Xdebug
- Cập nhật file `launch.json`
Menu VScode -> Run -> Add Configuration -> PHP -> launch.json
- Cập nhật nội dung file như sau:

```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Listen for XDebug",
            "type": "php",
            "request": "launch",
            "port": 9090,
            "ignore": [
                "**/vendor/**/*.php"
            ]
        },
        
        {
            "name": "Launch currently open script",
            "type": "php",
            "request": "launch",
            "program": "${file}",
            "cwd": "${fileDirname}",
            "port": 9090
        }
    ]
}
```
- Lưu ý : có thêm mục `ignore` để tránh bị lỗi khi debug Laravel
- Sau đó đặt breakpoint, Run Listen Debug, chạy web và tiến hành debug

