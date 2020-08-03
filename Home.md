# jQuery + RequireJS + Underscore.js + Mock.js

在编写ASP程序的时候，通常都会用到
**<!--#include virtual/file="path/filename"-->**
把一段相对独立的文件代码嵌套到当前页面中来。
在实际的使用中很多人对"file"和"virtual"的使用不太理解，导致页面执行的时候会出现错误。
现就该问题作一个简述。　　 
使用"file"的时候，等号后面使用的是相对路径。所谓相对路径，是以当前文件所在的文件夹作为始点，通过路径搜索，得到其它文件（或文件夹）与当前文件的路径关系。
使用"virtual"的时候，等号后面使用的是绝对路径。绝对路径，是以网站根目录作为始点，通过路径搜索，得到文件（或文件夹）的完整路径。

# nginx 开启 ssi

worker_processes  1;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    sendfile        on;
   
    keepalive_timeout  65;

    server {
        listen       80;
        server_name  localhost;
        # 开启ssi 
        ssi on;
        ssi_silent_errors on;
    
        location / {
            # 这里路径记得修改
            root   D:\\imooc\\test;
            index  index.html index.htm;
        }       
    }

}

