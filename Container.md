このエントリでは `docker run` を中心としたコンテナの操作コマンドについて説明します。

## docker run

`docker run` は Docker Image から Docker Container を起動します。ローカルにイメージが存在しない場合はダウンロードを行ってから起動を行います。

起動時に様々なオプションが指定可能なため、


で、マウントポジションの指定やポートマップ、環境変数を与える事により、

## docker run --name

`docker run --name {RUN-NAME} {IMAGE-NAME}` でコンテナにわかりやすい名前をつけてイメージからコンテナを起動できます。

名前を付けたコンテナは、起動時に発行される CONTAINER-ID のかわりに RUN-NAME を使って `docker stop {RUN-NAME}` などの操作を行う事ができます。

以下では nginx イメージに webserver という名前を付けてコンテナを起動しています。

```
docker run -d -p 80:80 --name webserver nginx
```

既に同じ名前のコンテナが存在する場合はエラーになります。 `docker ps -a` で停止中のコンテナも含めて列挙し、確認してください。


## docker run -v

`docker run -v` で、ホストOS側のディレクトリをコンテナ側のディレクトリとしてマウント(共有)することができます。

`docker run -it -v /Users/uupaa/Desktop:/Desktop r-base bash` は、ホストOSの ~/Desktop ディレクトリを r-base コンテナの /Desktop としてマウントします。

```sh
docker run -it -v /Users/uupaa/Desktop:/Desktop r-base bash

    > Unable to find image 'r-base:latest' locally
    > Status: Downloaded newer image for r-base:latest

root@e0015bf3ac3a:/# ls

    > bin  boot  Desktop  dev  etc  home  lib  lib32  lib64  libx32  media  mnt  opt	proc  root  run  sbin  srv  sys  tmp  usr  var
                 ~~~~~~~
```

マウントしている状態で、コンテナ側で /Desktop/a.txt を作成すると、ホスト側にも /Desktop/a.txt が登場します。

```sh
root@e0015bf3ac3a:/# touch Desktop/a.txt
```

ホストOS側で a.txt を消すと、コンテナ側でも消滅します。

ホスト側のパスは、絶対パスを指定する必要があります。相対パスは指定できないため、カレントディレクトリ以下のディレクトリをマウントする場合は $(pwd)/dir:container-path のように指定します。

リードオンリーにすることも可能で、 `docker run -it -v /Users/uupaa/Desktop:/Desktop:ro r-base bash` のように `:ro` を追加します。


Macでは、デフォルトで以下のディレクトリがマウントされています

- /Users/
- /Volumes/
- /private/
- /tmp

マウントしているディレクトリの DISK I/O は極端に遅くなるため、
マウントした状態でファイルの更新監視などは厳しいとの事です。


## docker run -p

`docker run -p` を使うとホストとコンテナのポートマップを行います。

`docker run -p 8888:80 -d nginx` は ホストOS側の8888ポートをコンテナ側の80ポートにマップし、バックグラウンドで nginx イメージのコンテナを起動します。

`-P` は全ポートをマップします。

`docker run -P -d nginx` とすると、全ポートを公開した状態になります。

## docker run -d

`docker run -d` を使うとコンテナをバッググラウンドで動作させることができます。

## docker run -it

`docker run -it` を使うとコンテナにログインし、シェル上で操作できます。

`docker run -it --name nginx nginx bash` とすると名前付きのコンテナを作成し、コンテナにログインすることができます。

この時はイメージに元から記述されている `CMD ...` は実行されません。

## docker run -e

`docker run -e` は環境変数の設定します。

`docker run -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root mysql` は、ポート3306をマップし、環境変数を設定した状態で mysql イメージのコンテナを起動します。

## docker run --link

`docker run --link` はコンテナ同士を連携させます。

`docker run -p 8000:80 -d --link mysql:mysql wordpress` は、ポストOS側の8888ポートをコンテナ側の80ポートにマップし、
MySQLコンテナとWorkPressコンテナを連携させた状態で、バックグラウンドでwordpressコンテナを起動します。

## docker exec

`docker exec` は動作中のコンテナでコマンドを実行します。

`docker exec wordpress ps alx` は WordPress コンテナの中で ps コマンドを実行します。

## docker ps

`docker ps` は起動しているコンテナを列挙します。

`docker ps -a` は停止しているコンテナも含めた全てのコンテナを列挙します。

`docker ps -l -q` で最後に作成したコンテナを得られます。

## docker stop

`docker stop` はコンテナを停止させます。コンテナを再開させるには `docker start` を使います。

`docket stop webserver`

## docker rm

`docker rm` はコンテナを削除します。

`docker run -d -p 8888:80 --name webserver nginx` で起動したwebserverコンテナを、`docker rm webserver` で削除できます。

停止しているコンテナを一括削除したい場合は、 ``docker rm `docker ps -a -q` `` を使います。



