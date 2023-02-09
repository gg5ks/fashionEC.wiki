# Flow
* (0):毎日の作業
* (1):レビュー毎
* (2):進捗報告毎

### develop branch の作成
* Create branch:{新しいブランチ名}from master
* Create branch:{新しいブランチ名}from {既存のブランチ名}

### (1)feature-* branchの作成
* git checkout (branch名)
* Create branch:{新しいブランチ名}from {既存のブランチ名}

### (0)coding
* git checkout branch名

### (0)commit
* remote repository pull => 1,アプリケーションを右クリック　2,プルをクリック　
* git add 追加ファイル => eclipse +button click
* git commit -m => eclipse comment field 「"コミットメッセージ（FMT：<　Type　>　:　 #<　Issue Number　> <　Title　>）"」

### (0)push feature-*
* git push origin branch名

### (1)Pullrequest
(※)別途PullrequestFMTを参照
* Githubで対象のブランチを選択し、「New Pull Request」をクリック
* マージ元・先のブランチの設定
　　feature-* => develop
* レビュアーの設定
* レビュー内容の入力(※)
* レビュー・マージ対象のソースコードを確認

### (1)merge develop
* GitHub(Pull requests)タブを開き、(Files changed)から変更されたソースコードを確認
* 指摘：コメントを追加
* Conversationタブ「Merge pull request」をクリックしてレビューを完了

### (2)merge master

# Define
## Roles
### members
* Code owner - RM
* Coder - S
* Coder - M

### role range
* RM - master branch
* S,M - develop branch , feature -* branch

## branch
### branch-name
* master:マスター（大元）
* release:リリース用
* develop:開発用
* feature-*:作業用

### branch-rules
* 作業をする際は、developから作業ブランチを切る
* 作業が終わったらdevelopにマージする
* developからreleaseを切る→releaseでデプロイ検証→master,developにマージする

## Commit
### commit-timing
* ディレクトリ作成時
* 機能完成時


## Commit-message
### FMT
【<　Type　>　:　 #<　Issue Number　> <　Title　>】

### Type
* chore:ディレクトリ作成・変更
* feat:機能追加
* fix:UI/UX修正
* refactor:機能修正(UI/UX以外)

### IssueNumber
作成済みのIssueを参照して、#を用いて記載すること
#1 で記載するとリンクになる

### Title
FMT: directory + 要約

> ///ex) 利用者‐会員登録（user new）ディレクトリ作成
> ///ex) 利用者‐会員登録（user new）機能実装

## Pull request
### How to
https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request

### setting
* code owner
> Application repository => .github/CODEOWNERS の設置

> Github Setting => .github/CODEOWNERSで指定したアカウントをレビュアーとして設定

* マージにプルリクエストを必須

* 1人以上の承認が必須

# ReferenceMaterial
### Main
* https://qiita.com/itosho/items/9565c6ad2ffc24c09364
* https://zenn.dev/itosho/articles/git-commit-message-2023

### Commit message
* https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/
* https://medium.com/swlh/writing-better-commit-messages-9b0b6ff60c67
* https://postd.cc/how-to-write-a-git-commit-message/
* https://meetup-jp.toast.com/839

### Issue
* https://qiita.com/cotolier_risa/items/210db74e6496d4359be7
* https://note.com/koushikagawa/n/n500e2f4d4019
* https://qiita.com/tkmd35/items/9612c03dc60b1c516969

### Pull request setting
* https://dev.classmethod.jp/articles/github-main-branch-protection/