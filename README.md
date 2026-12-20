# renovate-config

ohakutsu のリポジトリで共通に使う [Renovate](https://docs.renovatebot.com/) の shared preset。

## 使い方

各リポジトリの `renovate.json` で、この preset を `extends` に指定する。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>ohakutsu/renovate-config"]
}
```

リポジトリ固有の設定は、`extends` の後ろに書くと preset の設定を上書きできる。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>ohakutsu/renovate-config", ":automergeMinor"]
}
```

設定内容は [`default.json`](./default.json) を参照。
