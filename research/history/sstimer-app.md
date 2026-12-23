---
id: sstimer-app
kind: artifact
artifact: feature
title: sstimer(スライダーで時間を決めるタイマーのアプリ)
activity: implementation
status: active
date: 2022-11-15
catalog: app
does: 縦のスライダーを動かして離すだけで、60 分までのタイマーを始められる
use: Windows のパソコンで https://booth.pm/ja/items/4374429 を開く。無料版をダウンロードし、実行する。スライダーを分の目盛りに合わせて離すと、残り時間が減り始める
sample: https://booth.pm/ja/items/4374429
checked: 2026-12-23
note: 動作を確かめたのは、ソースからビルドした同じ版(1.0.0)である。BOOTH のファイル自体は確かめていない
sources: [src/App.tsx, src-tauri/tauri.conf.json, "https://booth.pm/ja/items/4374429"]
---

窓はいつも最前面に表示される。終わったときの音や声は、設定の画面で選べる。画面は React、時間の計測と音の再生は Rust(Tauri 1)で書かれている。

2026-12-23 に、main のソースを Windows Server 2025 でビルドし、起動した。スライダーを押すと 19 分のタイマーが始まり、残り時間が 18:57 から 10 秒後に 18:47 へ減った。音が鳴ることは確かめていない。
