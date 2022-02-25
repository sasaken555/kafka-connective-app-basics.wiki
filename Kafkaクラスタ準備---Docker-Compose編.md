## 事前準備

Dockerをインストールしていることを前提とします。

作業ディレクトリにこのリポジトリをクローンしてください。

```sh
$ cd /path/to/woking/directory

$ git clone https://github.com/sasaken555/kafka-connective-app-basics

$ cd kafka-connective-app-basics
```


## クラスタ構築

以下のディレクトリにKafkaクラスタをDockerコンテナで構築するための `docker-compose.yaml` が格納されています。

* Bitnami
  * setup/docker/bitnami-based
* Confluent
  * setup/docker/confluent-based

BitnamiまたはConfluentのコンテナイメージを利用した場合のサンプルがあるので、好きな方を使ってください。

```sh
$ # Bitnamiベースのコンテナイメージでクラスタを構築
$ cd setup/docker/bitnami-based

$ ls
docker-compose.yaml

$ docker compose up -d
```

## クリーンアップ

```sh
$ docker compose down
```
