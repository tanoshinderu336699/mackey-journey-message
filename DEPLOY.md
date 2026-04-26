# 🚀 デプロイ手順（GitHub + Vercel）

このフォルダをGitHubにアップロードし、Vercelで公開する手順です。

---

## 📋 前提

- GitHubアカウントを持っていること
- Vercelアカウントを持っていること（GitHubでログイン推奨）

---

## 🐙 ステップ1：GitHubにアップロード（GUI版・最も簡単）

### **1-1. リポジトリ作成**

1. 👉 https://github.com/new にアクセス
2. **Repository name**: `mackey-journey-message`
3. **Privacy**: `Private`（推奨）or `Public`
4. **Initialize**: 何もチェックしない（README等を追加しない）
5. **「Create repository」** をクリック

### **1-2. ファイルをアップロード**

1. 作成されたリポジトリのページで **「uploading an existing file」** リンクをクリック
2. このフォルダ内の以下のファイルを **すべてドラッグ&ドロップ**：
   - `index.html`
   - `README.md`
   - `vercel.json`
   - `.gitignore`
3. **「Commit changes」** をクリック

✅ これでGitHub側の準備完了

---

## ▲ ステップ2：Vercelにデプロイ

### **2-1. Vercelにログイン**

1. 👉 https://vercel.com にアクセス
2. **「Continue with GitHub」** でログイン

### **2-2. プロジェクト作成**

1. ダッシュボードで **「Add New」 → 「Project」** をクリック
2. **`mackey-journey-message`** リポジトリを選択
3. **「Import」** をクリック

### **2-3. 設定（そのままでOK）**

- Framework Preset: `Other`（自動検出）
- Build Command: 空欄
- Output Directory: 空欄
- Install Command: 空欄

### **2-4. デプロイ**

**「Deploy」** ボタンをクリック → 1〜2分で完了

---

## 🎉 完成！URLが発行されます

例：`https://mackey-journey-message.vercel.app`

このURLをクライアントに送るだけで、世界中どこからでもアクセス可能 ✨

---

## 🔧 更新方法

GitHubのリポジトリで `index.html` を編集（または新版アップロード）すると、
Vercelが**自動で再デプロイ**します。

---

## ⚙️ カスタムドメインの設定（オプション）

独自ドメインを使いたい場合：

1. Vercel ダッシュボード → プロジェクト → **Settings** → **Domains**
2. ドメインを追加（例：`mackey.example.com`）
3. DNSレコードをVercelの指示通りに設定

---

## 💡 トラブルシューティング

### **画像が表示されない**

- `index.html` 内に画像がbase64で埋め込まれているか確認
- ブラウザのキャッシュをクリア（Cmd+Shift+R / Ctrl+Shift+R）

### **APIキーエラー**

- 各クライアントが自分でGemini APIキーを設定する必要があります
- 管理者パネル（パスワード `admin-mackey`）から設定可能

---

## 🆘 サポート

問題が発生したらVercelダッシュボードの **Logs** タブで確認してください。
