Welcome to the Azuma_app wiki!

## Nginxメモ

- 設定ファイル
  - /etc/nginx/sites-enabled/default
    - デフォルト設定
  - /etc/nginx/nginx.conf
    - 何も分からん

- ログファイル
  - /var/log/nginx/access.log
    - アクセスログ
  - /var/log/nginx/error.log
    - エラーログ

## uwsgiのインストール手順

### 前提

- Python3系がインストールされていること

### 手順

```bash
apt-get install build-essential
apt-get install python-dev
pip install https://projects.unbit.it/downloads/uwsgi-lts.tar.gz
```