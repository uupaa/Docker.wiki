このエントリでは、[DockerHub](https://hub.docker.com/) 公式の [nginx](https://hub.docker.com/_/nginx/) イメージをベースに HTTP/2 に対応した独自イメージ(http2-nginx)を作成する手順について説明します。

Docket公式の nginx の Dockerfile は、 [github リポジトリ](https://github.com/nginxinc/docker-nginx/) から参照することができます。

- [Dockerfile](https://github.com/nginxinc/docker-nginx/blob/master/stable/alpine/Dockerfile)
- [nginx.conf](https://github.com/nginxinc/docker-nginx/blob/master/stable/alpine/nginx.conf)

このエントリを記載した時点では、以下のような構成になっています。

|                |        |
|----------------|--------|
| OS             | alpine linux version 3.5 |
| nginx version  | 1.12.0 |
| HTTP/2         | enable (--with-http_v2_module) |
| install path   | /etc/nginx |
| nginx.conf     | /etc/nginx/nginx.conf  |
| publish dir    | /usr/share/nginx/html/ |


- コンテナ生成時に nginx.conf があれば /etc/nginx/nginx.conf にコピーしてくれます( `COPY nginx.conf /etc/nginx/nginx.conf` )
- HTTP/2 を使うためには、以下のように設定を追加する必要があります

    ```
    listen              443 ssl http2;
    ssl_prefer_server_ciphers on;
    ssl_ciphers         AESGCM:HIGH:!aNULL:!MD5;
    ssl_certificate     /etc/nginx/http2.crt;
    ssl_certificate_key /etc/nginx/http2.key;
    ```

では、この構成を元に HTTP/2 に対応した http2-nginx を作成していきます。

## 独自の Docker Image を作成する

以下の Dockerfile を用意します。

```dockerfile
FROM nginx
MAINTAINER uupaa

COPY nginx.conf   /etc/nginx/nginx.conf
COPY html         /usr/share/nginx/html
COPY http2.crt    /etc/nginx/http2.crt
COPY http2.key    /etc/nginx/http2.key

EXPOSE 443
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Dockerfile と同じ場所に nginx.conf と、HTTP/2 用の自己証明書のペア(http2.{crt|key})を置きます。
また html ディレクトリ以下に index.html なども用意します。

```
  ▾ workspace/
    ▾ html/
      ▾ lib/
          a.js
        index.html
      Dockerfile
      http2.crt
      http2.key
      nginx.conf
```

http2.* の作成手順は [ESModules + nginx --with-http2 on Mac](http://qiita.com/uupaa/items/223b9e2e4f27aaeeb578) を参考にしてください。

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
+       ssl_certificate     /etc/nginx/http2.crt;
+       ssl_certificate_key /etc/nginx/http2.key;
+
+       location / {
+           root   /usr/share/nginx/html;
+           index  index.html index.htm;
+       }
```

これらのファイルはコンテナ起動時に `COPY ...` でコンテナ側にコピーされます。

`docker build -t http2-nginx .` で http2-nginx イメージを作成します。

```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
http2-nginx         latest              ad7da8f0c3ac        11 seconds ago      109 MB
nginx               latest              46102226f2fd        2 weeks ago         109 MB
```

`docker run --name my-nginx -d -p 80:80 -p 443:443 http2-nginx` でコンテナが起動します。

ホスト側のOSから https://localhost/ にアクセスしてみてください。

初回のみ "証明書に問題があります" といった警告が表示されるかと思います。
アクセスを許可することで HTTP/2 が利用可能になります。


