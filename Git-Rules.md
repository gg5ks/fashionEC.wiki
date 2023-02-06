# Flow
# Define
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

### Title
What's add or update or delete???
* user (or admin)-directory

///ex) 利用者‐利用者登録（user new）作成

## pull request