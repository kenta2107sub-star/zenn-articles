---
title: "Claude Codeのサンドボックスで止まらずにskillsとhooksを直す手順"
emoji: "🧱"
type: "tech"
topics: ["claudecode", "claude", "ai", "github"]
published: true
---

> 観測日: 2026-10-07、2026-11-19 ／ 記事の作成: 2026-12-04（Claude Code 2.1.335、macOS 13.7.8）
>
> 2026-12-27 訂正: `gh` をサンドボックスの「中から使える」と書いていましたが、正しくは外で動きます。

この記事で分かること

- Bash サンドボックスを有効にした Claude Code で、`~/.claude/skills` や `hooks` のファイルを直すときの道具の選び方
- サンドボックスの中で `git pull` と `git push` が通らないときの役割の分け方
- `gh` が TLS 検証で落ちるときの設定の足し方

対象の読者: Claude Code の Bash サンドボックスを有効にしていて、スキルやフックを Claude に直させると「Operation not permitted」で止まる人

サンドボックスを有効にすると、`additionalDirectories` に `~/.claude` を入れていても、Bash からは書けない場所が残ります。
私の環境では、スキルとフックの書き換えは Edit と Write に任せ、commit までを Claude に、pull と push を自分のターミナルに、と役割を分けました。
`gh` だけは、設定に1行足して、サンドボックスの外で動かしています。

## 困っていたこと

2026-11-02、スキルの本文の一部を別ファイルへ移す作業を Claude Code に頼みました。
プランは承認済みで、移す手順は `sed -n '89,494p' SKILL.md > references/patterns.md` の1行です。
承認したのだから通るに違いない、と考えていました。

ところが、この1行は skills の下への書き込みとして止まりました。
同じ回に、`diff "$A" -` も「Operation not permitted」で落ちています。
こちらがなぜ止まったのかは、まだ確かめていません。

2026-11-11 には、別のリポジトリで `git pull` と `git ls-remote` が「could not read Username for 'https://github.com'」で落ちました。
commit までは通っています。
認証の情報は osxkeychain と gh から読む設定です。

## 書けない場所を決めているもの

`additionalDirectories` に `~/.claude` があっても、Bash サンドボックスは書き込み禁止の一覧に並ぶ場所を止めます。
私の `settings.json` では、`sandbox.filesystem.denyWrite` に次の場所を並べています（抜粋）。

```json
"denyWrite": [
  "~/.claude/hooks",
  "~/.claude/settings.json",
  "~/.claude/plugins",
  "~/.claude/skills",
  "~/.claude/agents"
]
```

この一覧に無い `~/.claude` 直下や plans、knowledge には、Bash からも書けます。

止める仕組みはもう1つあります。
私は、Bash から `~/.claude` へ書き込むコマンドを止めるフックを自分で書いて入れています。
このフックは、承認済みのプランがあると外れます。
サンドボックスのほうは承認とは関係がないので、プランを承認しても外れません。
2026-11-02 の1行が承認後に止まったのは、skills がサンドボックスの一覧に入っていたためです。

## 手順

いまの手順は次の4つです。

1. 禁止の一覧を先に確かめる
2. skills と hooks のファイルは Edit と Write で直す
3. 長い本文を移すときは、一時ファイル同士で diff を取る
4. commit までを Claude に任せ、pull と push は自分で打つ

### 禁止の一覧を先に確かめる

サンドボックスが無効なセッションには、この記事の話は当てはまりません。
禁止の一覧は、セッションのシステムプロンプトに入る sandbox の設定で確かめます。
自分で足した場所は、`settings.json` の `sandbox.filesystem.denyWrite` に並んでいます[^deny]。

[^deny]: 書き込み禁止の設定の項 https://code.claude.com/docs/en/sandboxing

### skills と hooks のファイルは Edit と Write で直す

`~/.claude/skills` と `hooks` の下のファイルは、Edit と Write で作り、直します。
プランにも、Bash での書き込み（`sed > file`、`cp`、ヒアドキュメント）を書かせません。
プランに書いてあると、承認したあとの実行の段で止まるからです。

### 長い本文を移すときは、一時ファイル同士で diff を取る

長い本文を別ファイルへ移すときは、Write で書き写したものが元と一致しているかを確かめたくなります。
私は次の流れにしています。

1. 元の本文を `sed` で `$TMPDIR` に切り出す（これが比べる基準になる）
2. 移し先のファイルを Write で書く
3. 書いた中身も `$TMPDIR` に置き、`diff "$TMPDIR/ref" "$TMPDIR/new"` で比べる

比べる両方を一時ファイルにするのは、`diff "$A" -` の形が 2026-11-02 に「Operation not permitted」で落ちたからです。

### commit までを Claude に任せ、pull と push は自分で打つ

サンドボックスの中の `git pull`、`git push`、`git ls-remote` は、通らない前提で組みます。
commit まではサンドボックスの中で通るので、Claude に任せます。
pull と push は、Claude Code のターミナル欄で自分で打ちます。

## gh だけは設定で通せる

`gh` の失敗は、push の認証とは別の症状です。
サンドボックスの中で `gh api` や `gh pr view` を呼ぶと、`tls: failed to verify certificate: x509: OSStatus -26276` で落ちます。
許可するドメインの一覧（`sandbox.network.allowedDomains`）に api.github.com を足しても変わりません。

同じサンドボックスの中で、curl と git は証明書の確認を通ります。
gh は macOS の証明書の確認（キーチェーンと trustd）に頼っていて、サンドボックスがそこへの接続を止めている、と推測しています（未検証です）。

公式の対処は、`settings.json` の `sandbox.excludedCommands` に `"gh *"` を足すことです[^tls]。

```json
"sandbox": {
  "allowUnsandboxedCommands": false,
  "excludedCommands": ["gh *"]
}
```

この設定に当たるコマンドは、サンドボックスの外で動きます。
書き込みと通信の制限が効かなくなるので、足すのは必要なコマンドだけにします。
`allowUnsandboxedCommands` が `false` のままでも効きます。
2026-11-20 に足したところ、`gh pr create`、`gh auth switch`、`gh api` が通りました。

足したあとも、gh は単独のコマンドで打たせます。
`&&` や `|` で別のコマンドとつなぐと、全体がサンドボックスに残り、キーチェーンを読めずに「token is invalid」と出ました。

[^tls]: code.claude.com の sandboxing の「Go-based CLIs fail TLS verification on macOS」の項 https://code.claude.com/docs/en/sandboxing

## まとめ

サンドボックスで止まる操作は、書き込み禁止の一覧と、中で通らない認証の2つに分けると手順が決まります。

- skills と hooks は Edit と Write で直し、プランにも Bash の書き込みを書かせない
- 長い本文を移したら、一時ファイル同士で diff を取って一致を確かめる
- commit までを Claude に任せ、pull と push は自分のターミナルで打つ
- gh は `excludedCommands` に足し、単独のコマンドで打たせる

まずセッションの sandbox の設定で禁止の一覧を開き、Claude に直させたい場所が並んでいないかを見てください。
