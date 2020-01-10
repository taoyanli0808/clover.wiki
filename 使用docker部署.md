# 使用docker安装

1. 使用MySql创建clover数据库并创建账号
> create database if not exists clover;  
> create user "clover"@"%" identified by "52.clover";  
> grant all privileges on `clover`.* to 'clover'@'%' ;  
> flush privileges;  

2. 修改config.py指向自己的数据库
> MYSQL = {  
>     'user': 'clover',  
>     'pswd': '52.clover',  
>     'host': '{your mysql ip}',  
>     'port': '3306',  
> }  

3.修改package.json的generate指向docker  
> "scripts": {
>     "dev": "cross-env BASE_URL=http://127.0.0.1:5000 NODE_ENV=development nuxt",  
>     "build": "cross-env BASE_URL=http://127.0.0.1:5000 NODE_ENV=production nuxt build",  
>     "start": "cross-env BASE_URL=http://127.0.0.1:5000 NODE_ENV=production nuxt start",  
>     "generate": "cross-env BASE_URL=http://{docker ip}:8080 NODE_ENV=production nuxt generate",  
>     "lint": "eslint --ext .js,.vue --ignore-path .gitignore ."  
> }
> _**注意，docker使用nginx转发请求，端口是8080.**_  

4.构建docker镜像并运行
> docker build -f Dockerfile .  
> docker images  
> docker run -itd -p 8080:8080 <image_id>  

5.访问docker使用平台  
> 打开浏览器输入http://{docker ip}:8080访问平台  