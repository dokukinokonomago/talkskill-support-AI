# 作業フロー

## 現在の前提

- 作業ディレクトリ: `/Users/dinho/Desktop/ITシステム制作/話す力サポートAI`
- リモートリポジトリ: `https://github.com/dokukinokonomago/talkskill-support-AI.git`
- リモートリポジトリは作成直後で空のため、最初にローカルで `main` を作成する
- 指定ブランチ名: `jinho2026/05/06`
- MVP仕様は `README.md` に反映済み

## Git作業フロー

新規リモートリポジトリが空の場合は、以下の流れで初期化する。

```bash
git init
git branch -M main
git remote add origin https://github.com/dokukinokonomago/talkskill-support-AI.git
git add README.md workflow.md
git commit -m "docs: define talkskill support ai mvp"
git push -u origin main
git checkout -b jinho2026/05/06
```

リモートの `main` がすでに存在する場合は、以下の流れで開始する。

```bash
git clone https://github.com/dokukinokonomago/talkskill-support-AI.git .
git checkout main
git pull origin main
git checkout -b jinho2026/05/06
```

すでにローカルにリポジトリがある場合は、以下で開始する。

```bash
git fetch origin
git checkout main
git pull origin main
git checkout -b jinho2026/05/06
```

## 開発フェーズ

### 1. 要件整理

- `README.md` を仕様の正本として扱う
- 仕様変更が発生したら `README.md` を先に更新する
- CRUDや画面仕様が増えたら、この `workflow.md` も更新する

### 2. 技術基盤作成

- Docker Compose を作成
- PHP 8.4 + Laravel 12 のアプリを作成
- Nginx、PHP-FPM、DBコンテナを構成
- DBは PostgreSQL または MySQL 8 を採用
- `.env.example` をMVP向けに整理

### 3. Laravel初期設定

- 認証機能を導入
- タイムゾーンを Asia/Tokyo に設定
- 日本語UIを前提に設定
- Vite + Tailwind CSS を設定
- テスト環境を設定

### 4. DB設計とCRUD

初期CRUD対象:

- users
- reflection_logs
- action_tasks

実装順:

1. migrations
2. Eloquent models
3. validation rules
4. controllers
5. routes
6. Blade views
7. feature tests

### 5. 個人情報保護処理

- 自由メモの注意文を画面に表示
- 個人情報らしき入力を検出
- AI送信前にマスク処理
- 保存対象をマスク済みテキストに統一
- 検出時は警告を表示し、ユーザーが修正できるUIにする

### 6. AIフィードバック生成

MVPでは以下のどちらかで実装する。

- Option A: ルールベース生成で先に体験を完成させる
- Option B: AI APIを使い、マスク済み情報だけ送信する

初期実装では、個人情報保護の検証を優先するため Option A から開始し、後でAI APIへ差し替え可能なサービスクラスに分離する。

### 7. 画面実装

実装順:

1. ホーム画面
2. 授業振り返り入力画面
3. AIフィードバック画面
4. アクション選択画面
5. タスクリスト画面
6. 過去ログ一覧
7. 過去ログ詳細

### 8. テスト

- ReflectionLog 作成テスト
- 個人情報マスクテスト
- AIフィードバック生成テスト
- ActionTask 保存テスト
- タスク完了チェックテスト
- 画面遷移のFeatureテスト

### 9. Docker動作確認

```bash
docker compose up -d --build
docker compose exec app php artisan migrate
docker compose exec app php artisan test
```

確認項目:

- ホーム画面が表示される
- 振り返りを保存できる
- フィードバックが生成される
- 明日のアクションを保存できる
- タスクリストで実施済みにできる
- 過去ログを確認できる

### 10. PaaSデプロイ準備

- 本番用 `.env` 項目整理
- APP_KEY、DB、SESSION、CACHE、LOG設定
- HTTPS前提の設定
- migration 実行手順
- storage 権限
- 個人情報保護方針の表示ページ追加

## 完了条件

- Dockerでローカル起動できる
- MVP範囲の画面が一通り使える
- DBに振り返りとタスクが保存される
- 自由メモのマスク処理が動作する
- テストが通る
- README.md と workflow.md が最新化されている

## 次回作業開始時の最初の確認

1. リモートGit URLを確認する
2. `main` から `jinho2026/05/06` を作成する
3. Laravel/Dockerの雛形を作成する
4. CRUD実装に合わせて `workflow.md` を更新する
