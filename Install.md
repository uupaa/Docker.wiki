このエントリでは Docker の [インストール](#install) と [動作確認](#%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D) および [設定](#setup) について説明します。

# Install

## Mac

[Docker Community Edition for Mac](https://store.docker.com/editions/community/docker-ce-desktop-mac?tab=description) から Docker.dmg をダウンロードしインストールします。

詳細は [公式](https://docs.docker.com/docker-for-mac/) を参照してください。

# 動作確認

インストールできたら Version を確認します。

```sh
docker --version

    > Docker version 17.03.1-ce, build c6d412e

docker-compose --version

    > docker-compose version 1.11.2, build dfed245

docker-machine --version

    > docker-machine version 0.10.0, build 76ed2a6
```

では、`docker run hello-world` でコンテナで動かして見ましょう。

```sh
docker run hello-world

    > Unable to find image 'hello-world:latest' locally
    > latest: Pulling from library/hello-world
    > 78445dd45222: Pull complete
    > Digest: sha256:c5515758d4c5e1e838e9cd307f6c6a0d620b5e07e6f927b07d05f6d12a1ac8d7
    > Status: Downloaded newer image for hello-world:latest
    >
    > Hello from Docker!
    > This message shows that your installation appears to be working correctly.
    >
    > To generate this message, Docker took the following steps:
    >  1. The Docker client contacted the Docker daemon.
    >  2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    >  3. The Docker daemon created a new container from that image which runs the
    >     executable that produces the output you are currently reading.
    >  4. The Docker daemon streamed that output to the Docker client, which sent it
    >     to your terminal.
    >
    > To try something more ambitious, you can run an Ubuntu container with:
    >  $ docker run -it ubuntu bash
    >
    > Share images, automate workflows, and more with a free Docker ID:
    >  https://cloud.docker.com/
    >
    > For more examples and ideas, visit:
    >  https://docs.docker.com/engine/userguide/
```

hello-world イメージがネットから自動でダウンロードされ、
コンテナが起動し、
**Hello from Docker!** を表示してすぐにコンテナが終了しました。

念のため、コンテナが起動しているか確認してみましょう。
起動中のコンテナは `docker ps` で確認できます。

```sh
docker ps

    > CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES

```

# Setup

## Mac

Mac の特定のディレクトリをコンテナと共有するには、Docker for Mac -> preferences -> Fire Sharing で共有したいディレクトリを追加し、
Apply & Restart ボタンをクリックします。

Docker に割り当てる CPU/RAMは preferences -> Advanced で変更できます。Disk Image の実際の場所も確認できます。


