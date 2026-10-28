## 概要
プロジェクトの開発を始める前に、ローカルのプロジェクトフォルダーをGitHubリポジトリに紐づける手順をまとめます。

## 手順

1. [Gitをダウンロードします](https://qiita.com/takeru-hirai/items/4fbe6593d42f9a844b1c)

2. インストール後、Git Bashを開き、プロジェクトフォルダーに移動します。

   ```bash
   cd "プロジェクトフォルダーのパス"
   ```

3. 次のコマンドを実行し、Gitリポジトリを初期化します。

   ```bash
   git init
   ```
   以下のコマンドを入力して```.git/```ディレクトリが出力されると成功です。
   ```bash
   ls -la
   ```
4. ローカルリポジトリに、GitHubのリモートリポジトリを登録します。

   ```bash
   git remote add origin <GitHubリポジトリのURL>
   ```

   ※ `<GitHubリポジトリのURL>` は、実際のURLに置き換えてください。

5. 接続確認
   ```bash
   git remote -v
   ```