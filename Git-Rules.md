# Flow
(0):毎日の作業
(1):レビュー毎
(2):進捗報告毎

### development branch の作成
### (1)feature-* branchの作成
### (0)coding
### (0)commit
### (0)push feature-*
### (1)pull request
### (1)marge development
### (2)marge master

# Define
## Roles
* Code owner - RM
* Coder - S
* Coder - M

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
#2で記載するとリンクになる

### Title
What's add or update or delete???
* user (or admin)-directory

///ex) 利用者‐利用者登録（user new）作成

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