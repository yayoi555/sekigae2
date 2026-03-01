# Firebase セットアップガイド

リアルタイム共有版グループ分けシステムを使用するための詳細な設定手順です。

## 📋 事前準備

### 必要なもの
- **Googleアカウント** (Gmail等)
- **インターネット接続**
- **パソコンでの作業** (推奨)

### 所要時間
- **初回設定**: 約15-20分
- **以降の利用**: 設定不要

---

## 🔥 Firebase プロジェクト作成

### 1. Firebase Console にアクセス
1. [Firebase Console](https://console.firebase.google.com/) を開く
2. Googleアカウントでログイン

### 2. 新しいプロジェクトを作成
1. **「プロジェクトを作成」** をクリック
2. プロジェクト名を入力
   - 例: `science-group-maker-2024`
   - 例: `理科グループ分け-田中先生`
3. **「続行」** をクリック
4. Google Analytics は **「無効」** を選択（不要）
5. **「プロジェクトを作成」** をクリック
6. 作成完了まで待機（1-2分）

### 3. Realtime Database の設定

#### 3-1. データベース作成
1. 左サイドバーの **「構築」** → **「Realtime Database」** をクリック
2. **「データベースを作成」** をクリック
3. **「米国中部」** を選択（推奨）
4. **「次へ」** をクリック

#### 3-2. セキュリティルールの設定
1. **「テストモードで開始」** を選択
2. **「有効にする」** をクリック

> ⚠️ **重要**: テストモードは誰でもアクセス可能な設定です。  
> 学校での使用期間が終了したら、データベースを削除することをお勧めします。

### 4. Web アプリケーション設定

#### 4-1. アプリの追加
1. プロジェクト概要画面で **「</>」** (Web) アイコンをクリック
2. アプリのニックネーム入力
   - 例: `グループ分けシステム`
3. **「Firebase Hosting も設定する」** は **チェックしない**
4. **「アプリを登録」** をクリック

#### 4-2. 設定情報の取得
設定画面に表示される `firebaseConfig` の情報をコピー:

```javascript
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "your-project.firebaseapp.com",
  databaseURL: "https://your-project-default-rtdb.firebaseio.com/",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
};
```

**このコードを必ずメモ帳等に保存してください！**

---

## 💻 HTMLファイルの設定

### 1. HTMLファイルの編集

#### GitHub で直接編集する場合:
1. GitHubリポジトリの `index-realtime.html` を開く
2. 鉛筆アイコン（編集）をクリック
3. 以下の箇所を探す（約60行目付近）:

```javascript
const firebaseConfig = {
    // ここにFirebaseの設定情報を入力
    // 例：
    // apiKey: "your-api-key",
    // authDomain: "your-project.firebaseapp.com",
    // databaseURL: "https://your-project-default-rtdb.firebaseio.com/",
    // projectId: "your-project-id",
    // storageBucket: "your-project.appspot.com",
    // messagingSenderId: "123456789",
    // appId: "your-app-id"
};
```

4. コメント部分を削除し、先ほどコピーした設定情報を貼り付け:

```javascript
const firebaseConfig = {
    apiKey: "AIza...",
    authDomain: "your-project.firebaseapp.com", 
    databaseURL: "https://your-project-default-rtdb.firebaseio.com/",
    projectId: "your-project-id",
    storageBucket: "your-project.appspot.com",
    messagingSenderId: "123456789",
    appId: "1:123456789:web:abcdef"
};
```

5. **「Commit changes」** をクリック

### 2. ファイル名の変更（推奨）

使いやすくするため、`index-realtime.html` を `index.html` にリネーム:

1. `index-realtime.html` ファイルを開く
2. 鉛筆アイコンをクリック
3. ファイル名部分で `index-realtime.html` → `index.html` に変更
4. **「Commit changes」** をクリック

---

## 🚀 動作確認

### 1. GitHub Pages での公開
1. リポジトリの **Settings** → **Pages**
2. **Source** で **"Deploy from a branch"**
3. **Branch** で **"main"** を選択
4. **Save** をクリック
5. 数分待機

### 2. システムの動作確認
公開されたURLにアクセスして確認:

#### ✅ 正常な場合
- 接続状態が **「🌐 リアルタイム接続中」**
- 「現在 1 人がオンライン」と表示
- 名前入力・性別選択が可能

#### ❌ 設定エラーの場合
- 接続状態が **「⚠️ 設定が必要です」**
- または **「❌ 接続エラー」**
- 設定情報を再確認してください

### 3. 複数端末でのテスト
- 別のブラウザやスマートフォンで同じURLにアクセス
- 一方で名前を登録すると、他方でもリアルタイムに表示される
- オンライン人数がカウントアップされる

---

## 🔒 セキュリティとプライバシー

### データの保存について
- **名前と性別のみ**が保存されます
- **他の個人情報は収集しません**
- データはFirebaseのサーバーに保存されます

### 使用期間と削除
理科授業での使用が終了したら、以下を推奨します:

#### データの削除
1. Firebase Console → **Realtime Database**
2. データ画面で **ゴミ箱アイコン** → **「削除」**

#### プロジェクトの削除
1. Firebase Console → **プロジェクト設定** （歯車アイコン）
2. **「プロジェクトを削除」**
3. プロジェクト名を入力して確定

---

## 🛠 トラブルシューティング

### よくあるエラーと解決方法

#### 🚫 「Firebase設定が完了していません」
**原因**: 設定情報が正しく入力されていない  
**解決**: 設定情報を再確認し、HTMLファイルを再編集

#### 🚫 「❌ 接続エラー」
**原因**: 
- Firebase プロジェクトが正しく設定されていない
- Realtime Database が有効になっていない

**解決**:
1. Firebase Console でプロジェクト確認
2. Realtime Database の状態確認
3. セキュリティルールが「テストモード」か確認

#### 🚫 「参加登録」ボタンが反応しない
**原因**: JavaScript エラーまたはネットワーク問題  
**解決**:
1. ブラウザの開発者ツールでエラー確認
2. インターネット接続確認
3. 別のブラウザで試行

#### 🚫 データが同期されない
**原因**: ネットワーク問題またはFirebase制限  
**解決**:
1. 接続状態確認
2. 別の端末で同じURLにアクセス
3. しばらく時間をおいて再試行

### サポート連絡先

技術的な問題で解決が困難な場合は、以下の情報を準備してお問い合わせください:

1. **使用ブラウザ** (Chrome、Safari等)
2. **エラーメッセージ** (スクリーンショット推奨)
3. **実行した手順**
4. **Firebase Console の画面** (スクリーンショット)

---

## 📚 追加情報

### Firebase 無料プランの制限
- **同時接続数**: 100人まで
- **データ転送**: 月10GB まで
- **ストレージ**: 1GB まで

> 学校での通常使用では制限に達することはほぼありません。

### システムの特徴
- **リアルタイム同期**: 全端末で即座に更新
- **オフライン対応**: 一時的な接続切断に対応
- **モバイル最適化**: スマートフォン・タブレット対応
- **データ永続化**: ページリロード後もデータ保持

### おすすめの使用方法
1. **事前テスト**: 授業前に先生の端末で動作確認
2. **URL共有**: QRコードで簡単アクセス
3. **進行管理**: 参加者数をリアルタイムで確認
4. **結果保存**: CSVダウンロードで記録保持

このガイドに従って設定することで、児童たちが各自の端末から参加できるリアルタイム共有システムが完成します！