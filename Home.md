takke 用の作業メモ

# git コマンド覚え書き

```bash
# sakura_master で git pull すると大量に remotes/sakura がついて来ちゃう
# これらの不要な remotes/sakura を削除する
$ for X in `git branch -a | grep remotes/sakura | grep -v master`; do echo $X | sed 's/remotes\///' | xargs git branch -d -r ; done
```

