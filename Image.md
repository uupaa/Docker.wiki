このエントリでは Docker Image の操作について説明します。

## 汎用イメージ

[DockerHub](https://hub.docker.com/) で公開されている公式イメージの多くは、汎用的に利用できるように素なイメージとなっています。

`docker run -d -p 80:80 --name webserver -v /Users/foobar/tmp/nginx.conf:/etc/nginx/sites-enabled/default -v /Users/foobar/tmp/html:/var/www nginx` のように引数を使って動作する環境を作成することもできますが、
おすすめは公式イメージをベースに HTTP/2 をサポートする独自のイメージを作成することです。

独自イメージの作成方法は [http2-nginx](http2-nginx) を参照してください。

## docker images

`docker images` は、ローカルに存在するイメージを列挙します。

## docker rmi

`docker rmi` は、ローカルに存在するイメージを削除します。

`docker rmi nginx` で nginx イメージを削除します。

## docker build

Dockerfile を作成し、`docker build -t {USER-NAME}/{IMAGE-NAME}:{VERSION}` で docker image をビルドできます。

```
FROM nginx
WORKDIR /usr/share/nginx/html
RUN echo "<h1>hello world</h1>" > index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

`docker build -t uupaa/hoge:latest .`

## docker push

`docker push` で DockerHub にローカルイメージを publish します。

`docker login` で DockerHub にログインを行い、
`docker push {USER-NAME}/{IMAGE-NAME}:{VERSION} でビルドしたイメージを publish します。

