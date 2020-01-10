# 使用docker安装
1. 使用MySql创建clover数据库并创建账号
CREATE DATABASE IF NOT EXISTS clover;

1. 修改config.py指向自己的数据库
MYSQL = {
    'user': 'clover',
    'pswd': '52.clover',
    'host': '127.0.0.1',
    'port': '3306',
}
2. docker build -f Dockerfile .
3. docker images
4. docker run -itd -p 8080:8080 <image_id>