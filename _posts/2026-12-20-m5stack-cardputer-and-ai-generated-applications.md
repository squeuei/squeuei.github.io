---
title: "M5Stack Cardputer and AI-generated Applications"
date: 2026-12-20 21:00 +09:00
tags:
    - computer
    - programming
    - thought
    - tool
---

[M5Stack Cardputer](https://docs.m5stack.com/ja/core/Cardputer "m5-docs")をずいぶん前に買って、プログラミングスキルも創造性も持ち得ない私は、そのままそれを死蔵してきた。ふと、これを使って[RPN](https://ja.wikipedia.org/wiki/%E9%80%86%E3%83%9D%E3%83%BC%E3%83%A9%E3%83%B3%E3%83%89%E8%A8%98%E6%B3%95 "逆ポーランド記法 - Wikipedia")電卓を作ったらどうかと考えた。事と場合によっては電卓がわりに使う[Julia](https://ja.wikipedia.org/wiki/Julia_(%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%E8%A8%80%E8%AA%9E) "Julia (プログラミング言語) - Wikipedia")をいちいち起動せずにすむ。

自分一人で作るスキルがあればいいのだが、残念ながら私はそうではなかった。そこで私は、[Orpie](https://github.com/pelzlpj/orpie "pelzlpj/orpie: Curses-based RPN calculator")を手本にして、要件を定義させ、[ESP-IDF](https://github.com/espressif/esp-idf "espressif/esp-idf: Espressif IoT Development Framework. Official development framework for Espressif SoCs.")を用いてアプリを構築するよう、Claude Opus 5.5に指示した。ものの数十分でビルドされたバイナリを含む実装が提供された。[QEMU](https://www.qemu.org/ "QEMU")を使ったテストまでされていた。私がするのは、ただ[既存のツール](https://github.com/espressif/esptool "espressif/esptool: Serial utility for flashing, provisioning, and interacting with Espressif SoCs")を使ってそれを実機へ書き込む事だけだった。文字が小さすぎるとか、フォントが見にくいとか、そういう細々としたわがままも、ただ私がケチをつけるだけでたちまち解決してしまった。元としたOSSがあるので、公開するとライセンス上の問題が発生するだろうと思う。一方で、自分の手元で動かしているだけならライセンス上の問題は発生しないと考える。だからそこに止めるつもりだ。

そりゃ、ソフトウェア産業の、特に上流工程の人たちは、夢中になるわけだよなと思う。もしもボックスが目の前にあるようなものだ。昔の人にとっての3Dプリンタやインクジェットプリンタもそうだったのかもしれない。でも、私の目でみると、これはものづくりではない。私自身に何ら技術的蓄積も生じないし、達成したこともない。それでも便利であることには変わりがない。なにせ、望んだらすぐに使えるものが出てくるのだから。これは古い考えなのだろうか。ちょうど、手書きしなければレタリングではないというのと同じように。それとも、現代の軟弱者に対する不快感なのだろうか。わからない。
