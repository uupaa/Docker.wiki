この Wiki ではこれから Docker を学ぶ人のためのポイントとなる情報を紹介していきます。

まずは [公式ドキュメント(英語)](https://docs.docker.com/) を参照してください。
日本語の情報は [Docker-docs-ja](http://docs.docker.jp/index.html) にもあります。

このエントリでは、Docket の最も基本的な利用方法である、イメージの取得とコンテナの起動、コンテナの終了とイメージの削除といった流れを紹介します。

インストールがまだな方は、[Install](Install) を参考にまずはインストールを行ってください。

## Try nginx image

nginx イメージを試して見ましょう。

`docker run -d -p 80:80 --name webserver nginx` を実行すると、nginx イメージに webserver という名前を付けた状態でコンテナ(プロセス)が起動します。
ブラウザで http://localhost にアクセスすると webserver コンテナが動作していることが確認できます。

```sh
docker run -d -p 80:80 --name webserver nginx

    > Unable to find image 'nginx:latest' locally
    > latest: Pulling from library/nginx
    > 36a46ebd5019: Pull complete
    > 57168433389f: Pull complete
    > 332ec8285c50: Pull complete
    > Digest: sha256:c15f1fb8fd55c60c72f940a76da76a5fccce2fefa0dd9b17967b9e40b0355316
    > Status: Downloaded newer image for nginx:latest
    > e4c8cbca10f26141cb29b75fab49f40dae70a01847ec5c2a78c5b7090ae65354
```

その状態で `docker ps` を実行すると、webserver の稼働状態を確認できます。

```sh
docker ps

    > CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS              PORTS                NAMES
    > e4c8cbca10f2        nginx               "nginx -g 'daemon ..."   About a minute ago   Up About a minute   0.0.0.0:80->80/tcp   webserver
```

webserver コンテナの停止は `docker stop webserver` を実行します。
停止したコンテナを再起動するには `docker start webserver` を実行します。
停止中のコンテナも含めて一覧表示するには `docker ps -a` を実行します。

```sh
docker ps -a

    > CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                      PORTS               NAMES
    > e4c8cbca10f2        nginx               "nginx -g 'daemon ..."   7 minutes ago       Exited (0) 3 seconds ago                        webserver
    > 6ce71316d51d        hello-world         "/hello"                 10 minutes ago      Exited (0) 10 minutes ago                       elastic_brahmagupta
```

コンテナを削除するには `docker rm -f webserver` を実行します。コンテナの削除はコンテナが起動していても可能です(停止後に削除されます)。

```sh
docker rm -f webserver

    > webserver

docker ps -a

    > CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                      PORTS               NAMES
    > 6ce71316d51d        hello-world         "/hello"            16 minutes ago      Exited (0) 16 minutes ago                       elastic_brahmagupta
```

コンテナを削除してもイメージは削除されません。ローカルに存在するイメージは `docker images` で列挙できます。


```sh
docker images

    > REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
    > nginx               latest              46102226f2fd        39 hours ago        109 MB
    > hello-world         latest              48b5124b2768        3 months ago        1.84 kB
```

不要なイメージは `docker rmi {IMAGE ID|REPOSITORY}` で削除できます。試しに nginx イメージを削除してみましょう。

```sh
docker rmi nginx

    > Untagged: nginx:latest
    > Untagged: nginx@sha256:c15f1fb8fd55c60c72f940a76da76a5fccce2fefa0dd9b17967b9e40b0355316
    > Deleted: sha256:46102226f2fd547f5bbabfcd3dac62cd0d3b7cc33a37a40dae38e088fbb70a38
    > Deleted: sha256:c0b12ee2963d151e3e5ff6e7cbd5877101adc6394c9bb5a2764905e407454d08
    > Deleted: sha256:86f1e4ccbe2c924248881bfbb94dd774bbdf49232e8b1ca77b1a2788bd2e045c
    > Deleted: sha256:f85d5ff897c4b43e5c17c8014d2ba402ce97487b538d033e3b57c535bde9cc73
```

ここまでが基本的な一連の動作になります。

実際に利用する場合は、nginx.conf の指定や公開するディレクトリの設定などが必要です。
そちらについては、[nginx](nginx) を参照してください。

