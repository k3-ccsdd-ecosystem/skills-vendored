# skills-vendored

輸入 skills と参照知識の集約（lockfile 管理、上流追従）

CCSDD エコシステムが外部から輸入する skill を、skills の CLI で無改変のまま集め、出所と hash を `skills-lock.json` に記録する（D4、D5）。ここに集めた skill は、core の取り込みスクリプトで core の `vendored/` に写し、core の配布物として製品リポジトリへ配る（core の L175〜L178）。

この README の構成:

1. 輸入している skill
2. skills の CLI の版と実行のしかた
3. 取り込みと追従の手順
4. リポジトリの設定
5. ライセンス

## 1. 輸入している skill

| skill | 置き場 | 上流 | 上流のパス | ライセンス | core の置き場 |
|---|---|---|---|---|---|
| frontend-design | `.agents/skills/frontend-design/` | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | `plugins/frontend-design/skills/frontend-design/` | Apache-2.0（フォルダの `LICENSE.txt`） | `vendored/fe/skills/frontend-design/` |

- 上流のコミットとフォルダの hash は `skills-lock.json` の `commit` と `computedHash`
- 置き場のファイルは手で変えない。改変が要るときは上流を fork し、fork から取り込む（claude-plugins-official は PR を受け付けない）

## 2. skills の CLI の版と実行のしかた

- 版: `skills@1.10.1`（[vercel-labs/skills](https://github.com/vercel-labs/skills)）。`npx skills@<版>` の形で版を固定して実行する。版を上げるときは、この節を直す
- 利用データの送信を止める: `DISABLE_TELEMETRY=1` を付ける
- 置き場をこのリポジトリの `.agents/skills/` だけにする: `--agent universal`。Claude Code 用の `.claude/skills/` や利用者のグローバルの置き場（`-g`）には入れない
- リンクではなくコピーにする: `--copy`
- 対話を止める: `-y`

## 3. 取り込みと追従の手順

コマンドは、このリポジトリのクローンのルートで bash から実行する。

新しい skill を取り込む（上流の skill のディレクトリの URL を渡す）:

```bash
DISABLE_TELEMETRY=1 npx skills@1.10.1 add https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design/skills/frontend-design --agent universal --copy -y
```

上流の更新を確かめる（更新か手の変更があれば終了コード 1）:

```bash
DISABLE_TELEMETRY=1 npx skills@1.10.1 check
```

更新を取り込む:

```bash
DISABLE_TELEMETRY=1 npx skills@1.10.1 update frontend-design -p -y
```

1. ブランチを切り、上の取り込みか更新を実行する
2. PR で SKILL.md と `skills-lock.json` の差分を読み、マージする
3. core のクローンで取り込みスクリプトを実行し、core に PR を出す（[core の保守の「輸入物の取り込み」](https://github.com/k3-ccsdd-ecosystem/core/blob/main/docs/how-to/maintain.md)）
4. core のマージの後、雛形と製品リポジトリへ配り直す（sync-core）

- `check` は、上流の同じリポジトリにある取り込んでいない skill を「new skills available」と表示する。取り込む skill を増やさないため、`update` に `--discover` を付けない
- 改行は LF に揃える（`.gitattributes`）。`computedHash` は CRLF を LF に揃えて計算するため、Windows で取り込んでも hash は変わらない

## 4. リポジトリの設定

main の ruleset、secret scanning と push protection、外部の貢献者の workflow の実行の承認は、リポジトリの設定でファイルからは効かない。所有者（リポジトリの管理者）が、このリポジトリのクローンのルートで 1 回だけ適用する（core の L233、L234、L306）。

定義（`.github/rulesets/main.json`）を変える PR をマージした後は、下のコマンドではなく、[core の保守の「リポジトリの設定の適用」](https://github.com/k3-ccsdd-ecosystem/core/blob/main/docs/how-to/maintain.md)の手順で、ruleset を適用し直す（core の L428）。

| 設定 | 内容 |
|---|---|
| ruleset `main`（`.github/rulesets/main.json`） | main の削除と force push の禁止、PR の必須（承認の件数 0）、bypass なし。CI が無いため、必須のステータスチェックは置かない |
| secret scanning と push protection | 秘密情報を含む push を GitHub が拒否する。公開リポジトリでは GitHub Secret Protection なしで使える |
| 外部の貢献者の workflow の実行の承認 | リポジトリのメンバーでない人のフォークからの PR の workflow を、所有者が承認するまで動かさない（画面では Settings > Actions > General の「Require approval for all external contributors」） |

```bash
gh api -X POST repos/k3-ccsdd-ecosystem/skills-vendored/rulesets --input .github/rulesets/main.json
gh api repos/k3-ccsdd-ecosystem/skills-vendored/rulesets --jq '.[].name'   # main が出る
gh api -X PATCH repos/k3-ccsdd-ecosystem/skills-vendored -f 'security_and_analysis[secret_scanning][status]=enabled' -f 'security_and_analysis[secret_scanning_push_protection][status]=enabled' --jq '.security_and_analysis | [.secret_scanning.status, .secret_scanning_push_protection.status]'   # ["enabled","enabled"] が出る
gh api -X PUT repos/k3-ccsdd-ecosystem/skills-vendored/actions/permissions/fork-pr-contributor-approval -f approval_policy=all_external_contributors
gh api repos/k3-ccsdd-ecosystem/skills-vendored/actions/permissions/fork-pr-contributor-approval --jq .approval_policy   # all_external_contributors が出る
```

- 適用の後は、main への変更は「取り込みと追従の手順」の 1・2 のとおり、ブランチと PR で行う（main への直接の push は拒否される）

## 5. ライセンス

- `.agents/skills/` の下の各 skill は、その skill のフォルダのライセンスに従う（frontend-design は Apache License 2.0。`LICENSE.txt`）
- このリポジトリでは無改変で取り込むため、変更の表示（Apache License 2.0 の第 4 条 (b)）は要らない。上流に NOTICE は無い
