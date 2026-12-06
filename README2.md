*This project has been created as part of the 42 curriculum by kasuzuki.*

# Born2beRoot

## Description

Born2beRootは、仮想マシンにGUIなしのLinuxサーバーを構築し、基本的なシステム管理とセキュリティを学ぶ課題です。

### Project description

**OS:** Debian を選びました。資料が多く、初めてのサーバー構築でも学習しやすいためです。Rocky Linuxはサーバー運用に適していますが、今回の自分には設定・学習の負担が大きいと考えました。一方、DebianではRocky Linuxと異なる管理方法を使うため、Rocky Linuxの運用を直接学ぶことはできません。

**主な構成・設計方針:**

- **仮想環境:** Linuxの学校PC上でVirtualBoxを使用。
- **ディスク:** 暗号化した領域上にLVMを設定し、`/`・`/home`・swapを分割。`/boot`は別領域。
- **ユーザー:** `root`と`kasuzuki`を作成し、`kasuzuki`を`sudo`・`user42`グループに所属させる。
- **セキュリティ:** AppArmorを有効化。パスワードポリシーとsudoの制限・ログ記録を設定。
- **通信:** SSHは4242番ポートを使用し、rootでのSSHログインを禁止。UFWで受信ポートを制限。
- **監視:** `monitoring.sh`をcronで起動時と10分ごとに実行し、wallで表示。

### 技術の比較

| 比較                 | 違い                                                                                                 | 今回の選択                                 |
| -------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Debian / Rocky Linux | どちらもサーバー向けLinux。管理方法や標準的な設定が異なる。                                          | 学習資料が多く、扱いやすいと感じたDebian。 |
| AppArmor / SELinux   | どちらもプログラムのアクセスを制限する。AppArmorは主にパス、SELinuxはラベルを基準に制御する。        | AppArmor                                   |
| UFW / firewalld      | どちらもファイアウォールの管理ツール。UFWはシンプルな設定、firewalldはゾーンを利用した管理ができる。 | UFW                                        |
| VirtualBox / UTM     | どちらも仮想マシンを動かすソフト。VirtualBoxはLinuxでも使え、UTMは主にmacOS向け。                    | 学校PCで使えるVirtualBox。                 |

## Instructions

VirtualBoxでVM「Born2beRoot」を起動し、ディスクのパスフレーズを入力してログインします。

ホストPCからSSH接続する場合（今回のポート転送設定）：

```bash
ssh -p 4242 kasuzuki@127.0.0.1
```

Debian内で監視スクリプトを手動実行する場合：

```bash
sudo /usr/local/bin/monitoring.sh
```

## Resources

### 参考文献

Linux | https://wa3.i-3-i.info/word1961.html
サーバー | https://wa3.i-3-i.info/word144.html
SSH | https://wa3.i-3-i.info/word11722.html
sshd | https://wa3.i-3-i.info/word13575.html
daemon | https://wa3.i-3-i.info/word11000.html
パーティション | https://wa3.i-3-i.info/word1724.html
LVM | https://eeengineer.com/linux-lvm-disk-expansion/
APT | https://note.com/genelab_999/n/n6fec3c0523dd
BIOS | https://wa3.i-3-i.info/word12418.html
GRUB | https://wa3.i-3-i.info/word15559.html
IPアドレス | https://wa3.i-3-i.info/word172.html
MACアドレス | https://wa3.i-3-i.info/word173.html
NAT | https://wa3.i-3-i.info/word11978.html
TTY | https://wa3.i-3-i.info/word11668.html

### AIの利用

ChatGPTとGeminiを用語の理解、設定やコマンドの調査、課題要件の確認、READMEの文章作成に使用しました。VMの設定と動作確認は自分で行いました。
