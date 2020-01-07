
# 准备软件
开发环境依赖python，nodejs与mysql。
* python支持3及以上版本
* nodejs支持10及以上版本
* mysql支持5.7及以上版本
***

# 安装依赖
* python及其依赖请进入项目根目录执行
> pip install -r requirements.txt
* node及其依赖请进入项目跟目录执行
> npm install
***

# 初始化数据库
* python manage.py db init
* python manage.py db migrate
* python manage.py db upgrade

# 创建Mysql账号
* 首先创建clover账号
> create user "clover"@"%" identified by "52.clover";
* 赋予账号访问数据库权限
> grant all privileges on `clover`.* to 'clover'@'%';  
> flush privileges;

# 启动开发换进
* python使用命令行启动
> python manage.py runserver
* node使用命令行启动
> npm run dev
打开浏览器访问http://localhost:3000 访问