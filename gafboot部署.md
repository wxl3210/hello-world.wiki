

[TOC]

# GAF-BOOT部署

本文档描述GAF-BOOT的部署，对于其依赖环境的部署不做详细描述。

## 1 部署方式简介

gaf-boot部署采用前后端分离的部署方式。对于前端生成的静态文件，使用nginx部署，对于后端采用jar的方式。使用nginx反向代理，做统一的入口。

## 2 部署环境

### 2.1 基础环境需求

- Linux操作系统，一般centos7以上

- JDK，一般jdk1.8以上版本

- Nginx

### 2.2 gaf-boot运行需求

- 数据库，一般PostgreSQL10、MySQL
- Redis
- MinIO
- IServer10.1以上，用于gaf的idesktop桌面插件，发布工作空间
- EFK，即ElasticSearch、Fluentd和Kiabana，日志收集、搜索和展示功能所需。（不必要）
- Grafana,用于对gaf-boot的监控，及首页监控仪表盘的展示。（不必要）

## 3 配置查看与修改

具体查看gaf源代码（用git拉取代码，或者直接下载），gaf-boot中的application.yml文件

## 4 部署流程

在安装依赖环境及参数配置完成后，按照以下流程部署gaf-boot。

### 4.1 后端打包

找到GAF源码的根目录gaf,切换到gaf-boot目录，执行以下命令打包

```shell
mvn clean package -Dmaven.test.skip=true
```

如图:

![image-20210421105500542](gaf-boot部署.assets/image-20210421105500542.png)

### 4.2 前端渲染

切换到gaf\gaf-web\gaf-webapp目录下,执行以下命令脚本渲染前端（注意：需要提前安装yarn）

```shell
yarn generate
```

![image-20210421112049147](gaf-boot部署.assets/image-20210421112049147.png)

执行后，会对工程进行服务端渲染，构建为dist目录。

然后，切换到gaf\gaf-web\gaf-mapapp目录下，同上一步操作，`yarn generate`

![image-20210423163723874](gaf-boot部署.assets/image-20210423163723874.png)

执行后会在当前目录下生成dist目录

### 4.3 上传jar和dist目录

将上两步构建的jar包和dist目录使用ftp工具上传到准备好的linux环境。

将gaf\gaf-boot\target下的gaf-boot-2.1.0-SNAPSHOT.jar上传到/opt/gaf-boot下

![image-20210421113631717](gaf-boot部署.assets/image-20210421113631717.png)

将gaf\gaf-web\gaf-webapp\dist下的所有上传到/usr/share/nginx/html/gaf-webapp/下

![image-20210423180306237](gaf-boot部署.assets/image-20210423180306237.png)

将gaf\gaf-web\gaf-mapapp\dist下的所有上传到/usr/share/nginx/html/gaf-mapapp/下

![image-20210423180412141](gaf-boot部署.assets/image-20210423180412141.png)

然后，使用ssh终端连接linux, 找到切换到nginx的安装目录下(本例是在/software/nginx/nginx-1.17.10/),例如：

```shell
cd /software/nginx/nginx-1.17.10/
```

![image-20210421141900455](gaf-boot部署.assets/image-20210421141900455.png)

```shell
cd conf/
vi nginx.conf
```

![image-20210421142028743](gaf-boot部署.assets/image-20210421142028743.png)

修改nginx的默认配置文件为，如下内容：

```

#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    #gzip  on;
    
    # You can proxy multiple instances 
	#upstream gafboot {
    #    server 127.0.0.1:8080;
    #    server 127.0.0.1:8081;
    #}
    
    server {
        listen       80;
        server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;
        location /viewer {
            alias  /usr/share/nginx/html/gaf-webapp/;
            index  index.html index.htm;
        }
        location /mapapp {
            alias  /usr/share/nginx/html/gaf-mapapp/;
            index  index.html index.htm;
        }
        
        #location / {
        #    root   html;
        #    index  index.html index.htm;
        #}

        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            #root   html;
            root   /usr/share/nginx/html;
        }
		
		# Single instance
        location / {
            proxy_pass   http://127.0.0.1:8080;
        }
        
        # You can proxy multiple instances
        #location / {
        #    proxy_pass   http://gafboot;
        #}
    }
}

```

`vi nginx.conf`后，输入"a"进入追加模式，删除所有内容，复制上面内容，用ssh终端粘贴。接着保存内容，esc->输入:wq->enter。如图

![image-20210421144341329](gaf-boot部署.assets/image-20210421144341329.png)

也可以提前编辑好同名文件，直接用ftp终端上传文件覆盖。

接着重新加载nginx,切换到nginx安装目录下的sbin

```shell
# 上一步位置在nginx安装目录/conf,接着执行以下命令，切换到nginx安装目录/sbin下
cd ../sbin
# 若没有启动nginx
./nginx
# 若已启动nginx则
./nginx -s reload
```

若后端需要部署多实例，则上面配置内容中只需用#注释 ”Single instance“下面的location块，取消注释 “You can proxy multiple instances”下面的localtion块和upstream块，默认采用轮序的负载均衡策略。

若需要对nginx做更多的配置可在此基础上修改。

### 4.4 启动后端

```shell
cd /opt/gaf-boot
java -jar gaf-boot-2.1.0-SNAPSHOT.jar 
```

![image-20210421145413360](gaf-boot部署.assets/image-20210421145413360.png)

若后端需要部署多实例，则指定端口启动`java -jar -Dserver.port=端口 gaf-boot-2.1.0-SNAPSHOT.jar `，同时在nginx的配置文件中，配置对应的ip地址和端口。

### 4.5 查看部署效果

访问nginx所在的域名或ip地址。

![image-20210421151629708](gaf-boot部署.assets/image-20210421151629708.png)

则gaf-boot部署完成。