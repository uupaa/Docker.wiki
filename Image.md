このエントリでは Docker Image の操作について説明します。

## 汎用イメージ

[DockerHub](https://hub.docker.com/) に公開されている公式イメージの多くは、汎用的に利用できるイメージとなっています。

[nginx](https://hub.docker.com/_/nginx/) イメージであれば、
`docker run -d -p 80:80 --name webserver nginx` とするだけで、すぐに活用できるように nginx.conf などの設定を含めた状態で公開したいところですが、
そのようにしてしまうと、特定条件下でしか利用できない専用のイメージになってしまいます。

イメージをより広く利用できるようにするには、できるだけイメージを素の状態で作成しておき、
`docker run -d -p 80:80 --name webserver -v /Users/foobar/tmp/nginx.conf:/etc/nginx/sites-enabled/default -v /Users/foobar/tmp/html:/var/www nginx` のように引数で設定を渡すようにしてください。

この例では、ホストOS側の /Users/foobar/tmp/nginx.conf がコンテナ側の /etc/nginx/sites-enabled/default としてマウントされることで nginx.conf を設定し、
また、/Users/foobar/tmp/html ディレクトリがコンテナ側の /var/www にマウントされる事で html ディレクトリ以下を公開するように動作します。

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



