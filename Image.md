このエントリでは Docker Image の操作について説明します。

## 汎用イメージ

nginx イメージなどの DockerHub にある公式イメージの多くは、
イメージ側に設定に関する記述がほとんどありません。

nginx イメージであれば、つい Root Directory や Proxy設定, 待ち受けポート番号といった動作するための情報(nginx.conf)を埋め込んでイメージを作成したくなりますが、
そのようにカッチリとした作りをしてしまうと、特定条件下でしか利用できない専用のイメージになってしまいます。

イメージをより広く利用できるようにするには、素の状態で作成しておき、
`docker run` での起動時に、`-v` で nginx.conf を与え、必要に応じて `-e`, `-p` を使って動作するための情報を与えてやります。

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



