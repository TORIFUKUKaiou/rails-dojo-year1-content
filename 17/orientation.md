# 第17回：Codespaceで自分のアプリづくりを進めよう

Codespaceは、ブラウザから開ける自分専用の開発環境です。前回書いたコードは、作業に使ったCodespaceにあります。

- **すでにアプリを作り始めた人**は、下の「1」で前回の続きを開きます。
- **これからアプリを作る人**は、[「2」でRailsが使えるCodespaceを作ります](#create)。

## 1. 前回のCodespaceを開いて作業を再開する

### 前回使ったCodespaceを探す

[GitHubのCodespaces一覧](https://github.com/codespaces)を開きます。前回と同じGitHubアカウントでログインしてください。

まず、一覧の上のほうにある、最近使ったCodespaceを見てください。第13回と同じ手順で作った場合は、`TORIFUKUKaiou/rails-tutorial-companion` と表示されています。

同じリポジトリから作ったものが複数あるときは、名前と最終利用時刻（`Last used`）を手がかりに選びます。画像の `obscure winner` は名前の例です。自分の画面では別の名前になります。

![Codespaces一覧でリポジトリと名前を確認し、行の右端の三点メニューを探す](images/list.png)

### ブラウザで開く

前回使ったCodespaceの行の右端にある `…` をクリックし、`Open in Browser` を選びます。

![三点メニューのOpen in Browser](images/open.png)

新しいタブでVS Codeが開くのを待ちます。`Stopping codespace...` と表示された場合は、まだ停止処理の途中です。

**次の画面が出た場合だけ**、`Restart codespace` をクリックして、同じCodespaceを起動します。

![Codespace is stoppedと表示されたときのRestart codespaceボタン](images/restart.png)

VS Codeが開いたら、左側のエクスプローラーで自分のアプリのフォルダを開き、前回編集したファイルがあるか確認してください。

> [!IMPORTANT]
> 一覧が空だったり、作ったはずのアプリが見つからなかったりしたら、ログイン中のアカウントと、ほかのCodespaceを確認してください。
> 新しくCodespaceを作っても、前回のファイルは引き継がれません。見つからないときは、新しく作る前に教員に相談してください。

前回のファイルが見つかったら、そのままアプリづくりを続けましょう。**「2」の操作は不要です。**

---

<a id="create"></a>

## 2. Railsが使えるCodespaceを新しく作る

[第13回のPractice](../13/practice.md)と同じように、RubyとRailsが入った環境を選びます。

### リポジトリから作成画面を開く

1. GitHubにログインし、[TORIFUKUKaiou/rails-tutorial-companion](https://github.com/TORIFUKUKaiou/rails-tutorial-companion) を開きます。
2. ファイル一覧の上にある緑色の `Code` をクリックし、`Codespaces` タブを選びます。

![CodeボタンとCodespacesタブ](images/code.png)

3. `Codespaces` の右側にある `＋` の隣の `…` をクリックします。ここで `Create codespace on main` を押すと、Railsの環境を選ぶ画面を飛ばしてしまいます。

![プラスの右隣にある三点メニュー](images/options.png)

4. `New with options...` をクリックします。新しいタブに作成画面が開きます。

![New with options...を選ぶ](images/new.png)

### Railsの環境を選んで作成する

`Dev container configuration` は、Codespaceにどんな開発環境を用意するかを選ぶ欄です。`Default project configuration` をクリックし、**`Rails 8.1.4.1 Ready`** を選びます。

![開発環境の選択肢にあるRails 8.1.4.1 Ready](images/rails.png)

`Branch` が `main`、`Dev container configuration` が `Rails 8.1.4.1 Ready` になっていることを確認します。`Region` と `Machine type` はそのままで、緑色の `Create codespace` を1回クリックします。

![Railsの設定を確認してCreate codespaceを押す](images/create.png)

ブラウザにVS Codeが開きます。初回は環境の準備に時間がかかります。

「このフォルダー内のファイルの作成者を信頼しますか？」と表示された場合は、今作成した授業用のCodespaceであることを確認してから「フォルダーを信頼して続行」をクリックします。

![授業用のCodespaceでフォルダーを信頼して続行する画面](images/trust.png)

### RubyとRailsが使えることを確認する

画面下の「ターミナル」に `$` が表示されるまで待ちます。ターミナルが見当たらないときは、左上のメニュー（☰）から「ターミナル」→「新しいターミナル」を選びます。

`$` の右側をクリックし、次のコマンドを1行ずつ入力して、毎回 Enter キーを押します。`$` は入力しません。

```bash
pwd
ruby -v
rails --version
```

| コマンド | 調べること | 確認する表示 |
|---|---|---|
| `pwd` | 今いるフォルダ | `/home/vscode` |
| `ruby -v` | Rubyのバージョン | `ruby 3.4.13` で始まる行 |
| `rails --version` | Railsのバージョン | `Rails 8.1.4.1` |

![ターミナルでRubyとRailsのバージョンを確認した例](images/terminal.png)

表示が違ったり、エラーが出たりしたら、その画面を教員に見せてください。

3つとも確認できたら、自分のアプリを作る準備ができました。次回は「1」の手順で同じCodespaceを開きます。今のうちに[Codespaces一覧](https://github.com/codespaces)で、作ったCodespaceの名前をメモしておきましょう。
