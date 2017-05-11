このエントリでは、[DockerHub](https://hub.docker.com/) 公式の [nginx](https://hub.docker.com/_/nginx/) イメージの利用について説明します。

DockerHub 上では、Dockerfile の中身は見れませんが、 [github リポジトリ](https://github.com/nginxinc/docker-nginx/) で [stable 版のDockerfile](https://github.com/nginxinc/docker-nginx/blob/master/stable/alpine/Dockerfile) や [nginx.conf](https://github.com/nginxinc/docker-nginx/blob/master/stable/alpine/nginx.conf) の内容をみることができます。

- OS
    - alpine linux version 3.5
- nginx
    - nginx の version は 1.12.0
    - nginx のインストール先は /etc/nginx
    - nginx.conf は /etc/nginx/nginx.conf に設置される
    - nginx が公開するディレクトリは /usr/share/nginx/html/ にある
    - コンテナを起動する際に nginx.conf をおいておくと /etc/nginx/nginx.conf にコピーしてくれる
        - `COPY nginx.conf /etc/nginx/nginx.conf`
    - --with-http_v2_module で configure されているが、デフォルトでは HTTP/2 周りの設定が不足している。以下を追加する必要がある

        ```
        listen              443 ssl http2;
        ssl_prefer_server_ciphers on;
        ssl_ciphers         AESGCM:HIGH:!aNULL:!MD5;
        ssl_certificate     /etc/nginx/http2servertest.crt;
        ssl_certificate_key /etc/nginx/http2servertest.key;
        ```

## 使い方

以下のコマンドで、nginx イメージを直接利用してもよいのですが、

```
docker run --name some-nginx -v /some/content:/usr/share/nginx/html:ro -d nginx
```

nginx イメージをベースにした Dockerfile を自身で作成することで、より目的にマッチしたイメージを作成することができます。


## 独自の Docker Image を作成する

以下の Dockerfile を用意し

```dockerfile
FROM nginx
MAINTAINER uupaa

COPY nginx.conf             /etc/nginx/nginx.conf
COPY html                   /usr/share/nginx/html
COPY http2servertest.crt    /etc/nginx/http2servertest.crt
COPY http2servertest.key    /etc/nginx/http2servertest.key

EXPOSE 443
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Dockerfile と同じ場所に nginx.conf と、HTTP/2 用の自己証明書のペア(http2servertest.{crt|key})を置きます。

http2servertest.* の作成手順は [ESModules + nginx --with-http2 on Mac](http://qiita.com/uupaa/items/223b9e2e4f27aaeeb578) を参考にしてください。

ホスト側から送り込む nginx.conf は [nginx.conf](https://github.com/nginxinc/docker-nginx/blob/master/stable/alpine/nginx.conf) をベースに server { ... } 部分を追加した物を用意します。

```diff
+   server {
+       listen          80;
+       server_name     localhost;
+       autoindex       on;
+       charset         UTF-8;
+
+       listen              443 ssl http2;
+       ssl_prefer_server_ciphers on;
+       ssl_ciphers         AESGCM:HIGH:!aNULL:!MD5;
+       ssl_certificate     /etc/nginx/http2servertest.crt;
+       ssl_certificate_key /etc/nginx/http2servertest.key;
+
+       location / {
+           root   /usr/share/nginx/html;
+           index  index.html index.htm;
+       }
```

nginx.conf と http2servertest.* はコンテナ起動時に `COPY ...` でコンテナ側にコピーされます。

あとは、
`docker build -t http2-nginx .` で http2-nginx イメージを作成し、  
`docker run --name my-nginx -d -p 80:80 -p 443:443 http2-nginx` でコンテナを起動してください。

