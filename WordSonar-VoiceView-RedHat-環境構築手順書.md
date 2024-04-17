# WSVV環境 RedHat構築

### 前提
* を想定した、WordsonarVoiceviewの環境設定手順書であるが、実際の作業についてはAWSのRedHat8.4のインスタンスで実施していて、実際環境と差異があることが想定される。適宜対応し、内容が実機と異なる場合にはこのドキュメントを更新すること。
* 環境構築には、インターネットよりのソフトウェアがダウンロード可能な環境を想定している

### 想定作業時間	
8Hの想定。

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
