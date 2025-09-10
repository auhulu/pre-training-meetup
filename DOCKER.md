# Docker ML 環境 (GPU, VS Code向け)

このプロジェクト用に、`pytorch/pytorch`(CUDA版) を Base にしたGPU向け機械学習コンテナを docker compose で用意しています。ローカルのプロジェクトディレクトリをコンテナ内 `/workspace` にマウントします。

VS Codeはローカルで開いたまま、コンテナ内Jupyterサーバに接続して `.ipynb` を編集・実行できます（Dev Container不要／JupyterLab不要）。

## 前提
- Docker / Docker Compose がインストール済み
- NVIDIA ドライバ + nvidia-container-toolkit がセットアップ済み（`gpus: all` を使用）
- VS Code + 拡張機能: Python, Jupyter

## 主要ファイル
- `docker/Dockerfile`: GPUベースイメージと追加パッケージ定義
- `docker/requirements.txt`: Jupyterサーバとデータ分析系の基本ツール
- `docker-compose.yml`: GPUサービスのみ（`gpus: all`）
  ※ `.devcontainer/` はオプション（使わない場合は無視してください）

## 使い方

### コンテナを起動（Jupyterサーバ自動起動: ポート 8888）
```bash
docker compose up -d --build
```

### VS CodeからJupyterサーバに接続
1. VS Codeでこのフォルダをローカルで開く
2. 拡張機能: Python と Jupyter を有効化
3. ステータスバー右の Jupyter 接続先をクリック → 「別のJupyterサーバに接続」
4. サーバURLに `http://localhost:8888` を入力（トークン空で起動しているためそのまま接続可能）
5. `.ipynb` を開き、上部のカーネル選択でコンテナ側Pythonを選択

### CUDAを認識しているか確認
コンテナ内のターミナルで:
```bash
python -c "import torch; print(torch.cuda.is_available()); print(torch.cuda.device_count())"
```

### ホストの UID/GID を使う (Linux)
コンテナ内のファイル所有者をホストユーザーに揃えたい場合、`docker-compose.yml` の以下を有効化します。
```yaml
user: "${UID:-1000}:${GID:-1000}"
```
その上で、以下のように環境変数を渡して起動します。
```bash
UID=$(id -u) GID=$(id -g) docker compose up -d --build
```

## ベースイメージの上書き
- `BASE_IMAGE_GPU` 環境変数で上書き可能 (既定: `pytorch/pytorch:2.4.0-cuda12.1-cudnn9-runtime`)

例:
```bash
BASE_IMAGE_GPU=pytorch/pytorch:2.4.0-cuda12.4-cudnn9-runtime docker compose up -d --build
```

## 備考
- `docker/requirements.txt` は `jupyter` と `ipykernel` のみを含むため、JupyterLabはインストールしていません（VS Codeでの.ipynb利用を想定）。
- `torchvision` など追加が必要な場合は、PyTorchに合わせてコンテナ内でインストールしてください。
- TensorBoardをポートで公開したい場合は `docker-compose.yml` の該当行を有効化してください。
