# Open WebUI + Ollama でローカルLLMをGUIで使うための備忘録

このREADMEは、**Open WebUI** と **Ollama** を使って、Windows環境でローカルLLMをGUI付きで導入・利用・削除するための手順を、自分用の備忘録としてまとめたものです。

想定用途：
- ChatGPT風の画面でローカルLLMを試したい
- モデルを自由にインストール・削除したい
- 軽量モデルから順に比較したい
- 将来的に自分のGitHubリポジトリへ置いて参照したい

---

## 1. この構成で何ができるか

- **Ollama**
  - ローカルLLM本体を管理する
  - モデルのインストール、起動、一覧表示、削除をCLIで行う

- **Open WebUI**
  - ブラウザ上でChatGPT風のUIを提供する
  - Ollama上のモデルをGUIで選んで会話できる

構成イメージ：

```text
[ブラウザ]
   ↓
Open WebUI
   ↓
Ollama
   ↓
ローカルLLM（phi3:mini / gemma / mistral など）
```

---

## 2. 前提環境

このメモは主に **Windows** を想定しています。

例：
- OS: Windows 11
- CPU: Intel Core i5-1035G4
- RAM: 8GB

RAM 8GB環境では、以下のようなモデル選びが現実的です。

- 軽量で動かしやすい: `phi3:mini`, `gemma:2b`, `tinyllama`
- やや重いが試せる可能性あり: `gemma:4b`
- 重くて厳しい: `llama3:8b` 以上

---

## 3. インストール手順

### 3-1. Ollama をインストール

Ollama公式サイトからWindows版をインストールする。

インストール後、コマンドプロンプトで確認：

```bash
ollama --version
```

これでバージョンが表示されればOK。

---

### 3-2. Open WebUI をインストール

Python環境がある前提で、以下を実行：

```bash
pip install open-webui
```

インストール確認：

```bash
open-webui --help
```

---

## 4. 起動手順

### 4-1. Ollama 側の準備

Ollamaは通常バックグラウンドで動作する。
必要なら、まず使いたいモデルをインストールする。

例：

```bash
ollama run phi3:mini
```

初回はダウンロードが始まり、完了後そのまま対話が始まる。
終了したければ `Ctrl + C`。

---

### 4-2. Open WebUI を起動

```bash
open-webui serve
```

初回起動では追加のダウンロードが走ることがある。
ログに以下のような表示が出たら、起動完了に近い。

```text
INFO:     Started server process [...]
INFO:     Waiting for application startup.
```

ブラウザで以下へアクセス：

```text
http://localhost:8080
```

開ければ成功。

---

## 5. モデルの導入方法

### 5-1. モデル一覧を確認

```bash
ollama list
```

---

### 5-2. 新しいモデルを導入

例：`phi3:mini` を導入

```bash
ollama run phi3:mini
```

他の例：

```bash
ollama run gemma:2b
ollama run gemma:4b
ollama run mistral
```

モデルがローカルに保存されると、Open WebUI側で選択可能になる。
ブラウザでモデル一覧に出ないときは、ページ再読み込みを試す。

---

## 6. モデルの削除方法

### 6-1. インストール済みモデルを確認

```bash
ollama list
```

例：

```text
NAME
phi3:mini
gemma3:1b
```

---

### 6-2. モデルを削除

例：`gemma3:1b` を削除

```bash
ollama rm gemma3:1b
```

削除後に再確認：

```bash
ollama list
```

---

### 6-3. 実行中で削除できない場合

現在動いているモデルを確認：

```bash
ollama ps
```

停止してから削除：

```bash
ollama stop gemma3:1b
ollama rm gemma3:1b
```

---

## 7. Open WebUI 上での使い方

1. `open-webui serve` でサーバー起動
2. ブラウザで `http://localhost:8080` を開く
3. 画面上部のモデル選択欄を開く
4. `phi3:mini` など使いたいモデルを選ぶ
5. チャット欄に入力して会話する

モデルを切り替えながら、回答品質や速度を比較できる。

---

## 8. RAM 8GB 環境でのおすすめモデル

### 第一候補

#### `phi3:mini`

```bash
ollama run phi3:mini
```

- 軽量なのに比較的賢い
- `gemma3:1b` より回答精度の向上が見込みやすい
- CPU環境でも比較的扱いやすい

---

### 第二候補

#### `gemma:2b`

```bash
ollama run gemma:2b
```

- Gemma系を軽量で試したいとき向き
- 1Bよりは改善を感じやすい

---

### 注意付き候補

#### `gemma:4b`

```bash
ollama run gemma:4b
```

- 2Bより賢くなりやすい
- ただし、RAM 8GBでは重さを感じる可能性がある

---

## 9. よく使うコマンド一覧

### バージョン確認

```bash
ollama --version
open-webui --help
```

### モデル導入

```bash
ollama run phi3:mini
ollama run gemma:2b
ollama run mistral
```

### モデル一覧

```bash
ollama list
```

### 実行中モデル確認

```bash
ollama ps
```

### モデル停止

```bash
ollama stop モデル名
```

### モデル削除

```bash
ollama rm モデル名
```

### Open WebUI 起動

```bash
open-webui serve
```

---

## 10. よくある詰まりポイント

### 10-1. `open-webui serve` が終わらないように見える

実際には、**サーバー起動後に待機しているだけ**の場合が多い。
以下を試す：

- ブラウザで `http://localhost:8080` にアクセス
- 5分以上何も変化がなければ再起動

```bash
Ctrl + C
open-webui serve
```

---

### 10-2. `ffmpeg` 警告が出る

```text
Couldn't find ffmpeg or avconv
```

音声機能を使わないなら、ひとまず無視してよい。

---

### 10-3. Hugging Face の警告が出る

`HF_TOKEN` 未設定や symlink 警告は、初学者用途なら致命的ではない。
ただし、ダウンロード速度やディスク効率に影響することがある。

---

### 10-4. Open WebUI にモデルが出てこない

- `ollama list` で実際に導入済みか確認
- Open WebUI のページを再読み込み
- Open WebUI を再起動

---

## 11. 自分用の運用ルール案

- まずは軽量モデルから試す
- 合わないモデルは消して容量を節約する
- 常用候補を 1〜2 個に絞る
- READMEに「使った感想」を追記する

記録例：

```md
## 使用メモ
- phi3:mini: 軽量で使いやすい。gemma3:1bより明らかに良い。
- gemma:4b: 賢いが少し重い。
```

---

## 12. GitHub にアップロードするときのメモ

このREADMEを含むディレクトリを、そのままリポジトリへ追加すればよい。

例：

```bash
git add open-webui-ollama-local-llm-guide
git commit -m "Add local LLM setup memo for Open WebUI and Ollama"
git push
```

---

## 13. ディレクトリ名候補

用途が伝わりやすい候補：

- `open-webui-ollama-local-llm-guide`
- `local-llm-open-webui-memo`
- `open-webui-ollama-notes`
- `local-llm-gui-setup`
- `ollama-open-webui-readme`

### 個人的なおすすめ

#### 1. わかりやすさ重視
`open-webui-ollama-local-llm-guide`

#### 2. 短さ重視
`open-webui-ollama-notes`

---

## 14. 今後追記したいこと

- モデル比較表
- 回答品質の主観評価
- RAG導入手順
- PDF読込の使い方
- 音声入力を使う場合の設定

---

## 15. ひとことまとめ

- **Ollama** でモデル管理
- **Open WebUI** でGUI利用
- `ollama run` で導入
- `ollama rm` で削除
- RAM 8GB ならまずは `phi3:mini` が有力

