# 2026-group-project

## ディレクトリ構成

```
2026-group-project/
├── ESPNOW/
├── Server_send/
├── Module/
├── Data/
│   ├── images/          # 画像データ
│   │   ├── raw/         # 処理前
│   │   └── processed/   # 処理後
│   └── logs/            # ログデータ
└── YOLO/
    ├── scripts/　　　　　# yolo実行スクリプト
    └── models/          # yoloモデル
```

---

## Git 運用ルール（3人開発用）

### 1. 基本方針
* **`main` ブランチへの直接 push は禁止**（必ず Pull Request 経由でマージする）
* **レビュー承認待ちは不要（セルフマージOK）**
  * PR を作成し、コンフリクト（競合）がないことを確認したら、作成者本人がそのまま `Merge pull request` を押してマージする


---

### 2. ブランチ構成と命名
* **`main`**: 常に動作する最新版のコード（直接編集しない）
* **`feat/〇〇`**: 各自の作業用ブランチ
* **`fix/〇〇`**: バグ修正・環境設定の修正用ブランチ

**ブランチ名の例:**
* `feat/yolo-inference`（YOLO推論スクリプトの追加）
* `feat/pi-camera`（Raspberry Pi カメラ入力の実装）
* `fix/path-error`（ファイルパスの修正）

---

### 3. 日常の開発フロー

#### ① 作業開始前（最新の `main` を取得してブランチを切る）
```bash
git switch main
git pull origin main
git switch -c feat/作業内容
```

#### ②作業・コミット・プッシュ
```bash
git add .
git commit -m "機能の概要（例: 推論スクリプトの雛形を追加）"
git push -u origin feat/作業内容
```

#### ③GitHub 上で PR 作成 → マージ
1. GitHub リポジトリ画面上部の 「Compare & pull request」 をクリック
   * ボタンが表示されていない場合は、「Pull requests」タブ →「New pull request」→ compare に自分のブランチを選ぶ

2. 変更内容を簡単に書いて 「Create pull request」 を押す

3. 「Able to merge（競合なし）」を確認し、「Merge pull request」 を押して完了
   * 競合（コンフリクト）が出た場合は、下の「競合が出たとき」を参照

4. マージ後に表示される 「Delete branch」 を押して、GitHub 上の作業ブランチを削除する

#### 競合が出たとき
最新の `main` を自分の作業ブランチに取り込み、手元で競合を解消してから push し直す。
```bash
git switch feat/作業内容
git pull origin main
# 競合したファイルを開き、<<<<<<< / ======= / >>>>>>> の部分を正しい内容に直す
git add .
git commit -m "main の変更を取り込み、競合を解消"
git push
```
push すると PR が自動で更新されるので、「Able to merge」になったことを確認してマージする。
どちらの変更を残すか判断できない場合は、マージせずにチャットで相談する。

#### ④マージ後の後片付け（ローカル環境）
```bash
git switch main
git pull origin main
git branch -d feat/作業内容
```