Welcome to the jobplus5-1 wiki!
## 准备工作
1、安装软件 apt-get install git python3-pip virtualenv mysql-server mysql-client libmysqlclient-dev

2、配置数据库 增加character_set_server=utf8到mysql配置文件，创建数据库

3、cp项目到本地 mkdir /srv/www;
              cd /srv/www;
              git clone https://github.com/wjstud/jobplus5-1;
              cp -a jobplus5-1/jobplus .;
              cd jobplus

4、修改pip源 vim ~/.pip/pip.conf

5、创建虚拟环境 virtualenv -p python3 venv(如出现locale error, 使用export LC_ALL='en_US.UTF-8'解决)

6、启动环境并安装项目所用包 source venv/bin/activate;pip3 install -r requirements.txt

7、更新数据库并生成测试数据 export FLASK_APP=manage.py,flask db upgrade;
                        flask shell;
                        from script.spider import FakerData;
                        f=FakerData();
                        f.fake_company();
                        f.fake_job()

## 使用Gunicorn运行flask web应用
1、安装gunicorn pip3 install gunicorn

2、运行gunicorn:
   
   1） gunicorn -b '0.0.0.0:80' -w 5 manage:app(5表示5个进程最好设置 2 * cpu核数 + 1)
  
   2） mkdir etc;
      echo "import multiprocessing\nbind = '127.0.0.1:5000'\nworkers = multiprocessing.cpu_count() * 2 + 1" > etc/gunicorn.py; 
      gunicorn -c etc/gunicorn.py manage:app

## 使用supervisor管理gunicorn
1、安装supervisor apt-get install supervisor

2、配置supervisor mkdir /var/log/jobplus;
                 echo "[program:jobplus]\ndirectory = /srv/www/jobplus\ncommand = /srv/www/jobplus/venv/bin/gunicorn manage:app -c /srv/www/jobplus/etc/gunicorn.py\nautostart = true\nautorestart = true\nredirect_stderr = true\nstdout_logfile = /var/log/jobplus/supervisord.log" 
> /etc/supervisor/conf.d/jobplus.conf

3、启动 supervisord -c /etc/supervisor/supervisord.conf

4、控制gunicorn supertvisorctl stop|start all|jobplus

## 使用nginx连接gunicorn
   `添加配置文件到 /etc/nginx/sites-available 下，配置文件名称可以是 jobplus`

   `nginx 配置文件中需要配置监听在 80 端口`

   `nginx 配置文件中需要配置 static 目录，可以让对 static 目录静态资源访问由 nginx 来处理，不用进入到 Flask Web 应用中处理，可以有更高的效率`

   `nginx 配置文件中需要配置 upstream，用来连接后台的 gunicorn，连接方式可以使用端口号进行连接（这里注意 gunicorn 运行端口不要使用 80)`

   `配置文件完成后，需要在 /etc/nginx/sites-enabled 文件夹中创建软链接`

   `使用 supervisor 启动 gunicorn`

   `重新启动 nginx 加载配置文件 sudo service nginx restart`

   `测试 http://云主机IP地址 是否可以进入到 JobPlus 的首页`

1、安装nginx apt-get install nginx

2、删除默认的default文件 rm /etc/nginx/sites-enabled/default

3、添加jobplus配置文件 cp /etc/nginx/sites-available/default /etc/nginx/sites-available/jobplus

4、修改jobplus  location / 改成 { proxy_pass http://127.0.0.1.5000; }
  增加静态文件访问直接交给nginx  location /static { root /srv/www/jobplus/jobplus; expires 3d; access_log off; }

5、配置软链接 cd /etc/nginx/sites-enabled/;
            ln ../sites-available/jobplus