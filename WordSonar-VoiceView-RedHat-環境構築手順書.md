# WSVV環境 RedHat構築

### 前提
* を想定した、WordsonarVoiceviewの環境設定手順書であるが、実際の作業についてはAWSのRedHat8.4のインスタンスで実施していて、実際環境と差異があることが想定される。適宜対応し、内容が実機と異なる場合にはこのドキュメントを更新すること。
* 環境構築には、インターネットよりのソフトウェアがダウンロード可能な環境を想定している

### 想定作業時間	
12Hの想定。

## 仮想環境構築
RedHat8.4は仮想環境のDockerがサポートされていない。
したがって、RedHat公式の互換ソフトウェアである、Podmanを実装して対応する。

### Podman　インストール

```bash
sudo yum module install -y container-tools
```
#### インストールを確認
```bash
podman --version
```
![スクリーンショット 2024-04-17 17 53 55](https://github.com/a1816tk/memo/assets/38380572/b642a04b-ce3e-445c-9748-3e4cd48f4adf)


#### podman-dockerパッケージのインストール
```bash
sudo yum install -y podman-docker
```
### Dockerのバージョンを確認する
```bash
docker --version
```
![スクリーンショット 2024-04-17 18 24 36](https://github.com/a1816tk/memo/assets/38380572/5ed49eef-e70c-4609-b188-4263e38d07c0)

### docker-composeのインストール
```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

### バージョンを確認する
```bash
docker-compose version
```

### コンテナ名でコンテナ間通信用Plugin導入
```bash
sudo yum install podman-plugins
```

### Podman の常時起動設定
```bash
sudo su -
# podman.socketの自動起動設定
systemctl enable podman.socket
# podman.socketの起動
systemctl start podman.socket
```
## WSVV環境構築

### 1.ターゲット環境でパッケージを展開
```bash
cd /wordsonar/　#あくまで一例環境で適切なフォルダを設定すること
tar -zxvf WordSonarPackage_1_0.tar.gz
```
### 2.パッケージをDockerイメージへ登録
システムのバージョンが上がっていない場合や、それぞれのサーバーの個別のアップデート場合などは、該当のタグだけの処理で可能。その場合は以降の手順を該当タグについて行い、すべてのタグについて行う必要はない。
```bash
docker load -i wsvv-app.tar
docker load -i wsvv-ce_api.tar
docker load -i wsvv-postgres.tar 
docker load -i wsvv-redis.tar 
docker load -i wsvv-task_queue.tar 
docker load -i wsvv-web.tar
```

sudo docker compose -f docker-compose_aws_va.yml up -d --build


sudo docker compose -f docker-compose_aws_redhat.yml up -d

podman-compose -f docker-compose_aws_redhat.yml up -d

sudo docker compose down --remove-orphans
