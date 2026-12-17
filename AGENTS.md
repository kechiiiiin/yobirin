# yobirin — 作業の決まり

このリポジトリは 2 台の Mac から直す。

## コマンド

- `make test` — ユニットテスト（YobirinCore と検索パネル）
- `make build` — Release ビルド
- `make install` — ビルドして `~/Applications/呼鈴.app` へ入れ直し、起動する

## 落とし穴

- アクセシビリティの許可は署名が変わると外れる。ビルドはキーチェーンの Apple Development 証明書で署名する（Makefile がそうしている）。ad-hoc 署名（`-`）にはしない。テストだけは ad-hoc で回してよい

## 作業を始める前に更新を確かめる

コードに手を入れる前に毎回:

1. `git fetch origin`
2. `git log --oneline HEAD..origin/main` で、もう 1 台の PC が上げたコミットがないか見る
3. あれば `git pull --rebase origin main` で取り込む（手元に未コミットの変更があるなら、先に commit する）
4. 取り込んだら `make install` で入れ直してから作業する

## push の前にも確かめる

push の直前にも `git fetch origin` → `git log --oneline HEAD..origin/main` を見て、先行していれば rebase してから push する。
