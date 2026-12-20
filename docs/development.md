# 開発者向けドキュメント

## 設定を変えるとき

- `extends` は、土台の `config:recommended` を先頭に置き、残りを役割ごとに並べる。Renovate では後ろの preset が勝つので、preset を足すときは同じ役割のまとまりの末尾に足す
- `extends` を sort しない。sort すると `config:recommended` が途中に入り、前に置いた preset の設定を打ち消すことがある
- 待つ日数は、トップレベルの `minimumReleaseAge` で全マネージャーにかける。`security:minimumReleaseAge*` や、それを含む preset（`config:best-practices` など）は足さない。足すと、packageRules で一部のマネージャーの待つ日数が上書きされる

## 検証

変更したら、`renovate-config-validator` で検証する。ファイル名が `renovate.json` 以外だと Renovate 本体の設定（global config）として検証されるので、`renovate.json` という名前にコピーしてから検証する。

```sh
tmp=$(mktemp -d)
cp default.json "$tmp/renovate.json"
(cd "$tmp" && npx --package renovate -- renovate-config-validator --strict)
```
