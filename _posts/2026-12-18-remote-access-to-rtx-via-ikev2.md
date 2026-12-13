---
title: "IKEv2経由でRTXルータへVPNでリモートアクセスする"
date: 2026-12-18 21:00 +09:00
tags:
    - tips
    - computer
    - smartphone
    - linux
---

RTXはRTXでもヤマハの方。

IKEv2 VPNの設定はWebからでもできるようになった。しかし、リモートアクセスするクライアントの方は、簡単簡単と思っていても、案外スムーズにはいかないもので、いくつかの躓きポイントがある。

## ルータ側の設定

PSKの長さはNetworkManager-strongswanの制約に合わせるといいだろう。つまり、20文字以上である必要がある。
詳しくは[この記事](https://gihyo.jp/admin/serial/01/ubuntu-recipe/0926 "第926回　UbuntuからYAMAHA RTX830に設定したIKEv2に接続する \| gihyo.jp")を参照のこと。[strongswan公式の推奨](https://docs.strongswan.org/docs/latest/howtos/securityRecommendations.html#_pre_shared_keys "Security Recommendations :: strongSwan Documentation")通り、`openssl`の使えるPCで、以下のコマンドを用いて生成すればいいだろう。

```sh
openssl rand -base64 33
```

## 環境ごとのクライアント設定

### Android

設定すれば普通にアクセスできるはず。

### iOS / iPadOS / macOS

鍵交換アルゴリズムを普通には設定できないため、Apple Configuratorが必要。macがないなら手書きしなきゃいけない。

[YAMAHA RTX1210でリモートアクセスVPN (IKEv2)環境を作る（Mac/iPhone対応） #yamaha - Qiita](https://qiita.com/yyasuda/items/2d7ef460064a6a4b6699#apple-configurator)

### Linux (libreswan)

DNSSECを切らないと`pluto`が名前解決時に`bogus`判定してアクセスしに行かない。

`/etc/ipsec.conf`の以下の項目を`no`に設定する。

```conf
config setup
	dnssec-enable=no
```

その後、`sudo systemctl restart ipsec`すればつながる、はず！


### Linux (strongswan)

リモート側が証明書要求を送り、ルータ側が拒絶する。`charon-nm`がシステムCAを読みに行かないように設定すれば接続できるようになるが、他のVPNで証明書を使う場合にはこの手は使えない。

```sh
sudo mkdir -p /etc/strongswan-nm-noca
sudo tee /etc/strongswan.d/charon-nm-noca.conf <<'EOF'
charon-nm {
    ca_dir = /etc/strongswan-nm-noca
}
EOF
sudo systemctl restart NetworkManager
```

### Windows

私が調べた範囲で言えば、IKEv2 PSKのVPNリモートアクセスは簡単にはできそうにない。CAを使ったVPNにすればできると思うのだが……。

## 余談

ここ数週間の報道を見ていると、*弱い*形式の暗号しか使えないルータ機能でVPNを構築するのはリスクなのではないか、という疑念がよぎる。
