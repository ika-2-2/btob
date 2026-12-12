*This project has been created as part of the 42 curriculum by kasuzuki.*

# Born2beRoot

## Description

Born2beRootは、仮想マシン上にGUIを持たないLinuxサーバーを構築し、ユーザー管理、ディスク管理、認証、ネットワーク、セキュリティ、監視の基本を学ぶ42の課題です。

本プロジェクトでは、**VirtualBox**上にDebian GNU/Linux 13 (trixie)をインストールしました。必要最小限のサービスを構成し、暗号化されたLVM、SSH、UFW、AppArmor、sudo、パスワードポリシー、監視スクリプトを設定しています。

### Debianを選んだ理由

Debianはパッケージ管理にAPTを利用でき、資料が豊富で、必要な機能を少しずつ導入しながらLinuxの基本を学べるため選択しました。GUIを使わない最小構成にも適しています。

| 項目             | Debian                                         | Rocky Linux                                             |
| ---------------- | ---------------------------------------------- | ------------------------------------------------------- |
| 系統             | Debian系                                       | Red Hat Enterprise Linux互換系                          |
| パッケージ管理   | APT / dpkg                                     | DNF / RPM                                               |
| セキュリティ機構 | AppArmorを利用可能                             | SELinuxを標準的に利用                                   |
| 特徴・利点       | 資料が豊富で汎用性が高く、最小構成を作りやすい | RHEL互換環境の運用技術を学べる                          |
| 考慮点           | RHEL系の運用方法とはコマンドや設定が異なる     | 初学者にはSELinuxなどの設定が複雑に感じられることがある |

### 技術の比較

#### AppArmor vs SELinux

- **AppArmor**：主にパスを基準としたプロファイルでプログラムのアクセスを制御します。プロファイルを読みやすく、個別のアプリケーションを制限しやすい点が利点です。一方、パスに基づく管理には固有の制約があります。
- **SELinux**：セキュリティラベルとポリシーに基づいてアクセスを制御します。細かな強制アクセス制御が可能ですが、仕組みやポリシーの理解が必要です。
- **本プロジェクト**：DebianでAppArmorを有効にしています。

#### UFW vs firewalld

- **UFW**：比較的シンプルなコマンドでファイアウォールを設定できます。基本的なポート制御に適しています。
- **firewalld**：ゾーンやサービスを利用した柔軟な設定が可能で、複雑なネットワーク構成にも対応しやすい仕組みです。
- **本プロジェクト**：UFWを有効にし、受信は原則拒否、SSH用の `4242/tcp`のみ許可しています。

#### VirtualBox vs UTM

- **VirtualBox**：幅広いホストOSで利用でき、仮想ハードウェアやNAT・ポート転送を設定できます。環境によってはホストCPUのアーキテクチャなどの制約を受けます。
- **UTM**：macOS向けの仮想化ソフトウェアで、Apple Silicon環境でも仮想化やエミュレーションを利用できます。利用する方式によって性能や対応OSが変わります。
- **本プロジェクト**：42の学校PC（Linux）で扱いやすいVirtualBoxを選びました。

### 構築時の主な設計

| 項目             | 構成・方針                                                                                               |
| ---------------- | -------------------------------------------------------------------------------------------------------- |
| OS               | Debian GNU/Linux 13 (trixie)、GUIなし                                                                    |
| 仮想化           | VirtualBox、仮想ディスクはVDI                                                                            |
| ホスト名         | `kasuzuki42`                                                                                           |
| ストレージ       | 暗号化された領域の上にLVMを構成し、`root`・`home`・`swap`の論理ボリュームを用意。`/boot`は別領域 |
| ユーザー         | `root`と一般ユーザー `kasuzuki`。一般ユーザーを `user42`・`sudo`グループに所属させる             |
| SSH              | ポート4242で待ち受け、rootのSSHログインを禁止                                                            |
| ファイアウォール | UFWを有効化し、4242/tcpのみ受信許可                                                                      |
| アクセス制御     | AppArmorを有効化                                                                                         |
| パスワード       | 30日で期限切れ、変更の最短間隔2日、7日前に警告。文字数・文字種などをPAMと `libpam-pwquality`で制限     |
| sudo             | 認証試行回数・専用メッセージ・TTY・PATHを設定し、操作と入出力を `/var/log/sudo/`に記録                 |
| 監視             | Bashの `monitoring.sh`をcronで起動時と10分ごとに実行し、`wall`でログイン端末へ通知                   |

## Instructions

### 1. 仮想マシンを起動する

VirtualBoxで `Born2beRoot`を起動します。暗号化ディスクのパスフレーズを入力し、Debianのログイン画面でログインします。

### 2. SSHで接続する

今回の環境ではVirtualBoxのNATポート転送を使い、ホストPCの `127.0.0.1:4242`からゲストのSSHポート4242へ接続します。ホストPC側のターミナルで実行します。

```bash
ssh -p 4242 kasuzuki@127.0.0.1
```

NATやポート転送の設定が異なる環境では、接続先アドレスと転送設定を環境に合わせて変更してください。rootでのSSHログインは許可していません。

### 3. 主要設定を確認する

Debian内で以下を実行します。

```bash
# 現在のホスト名を表示する
hostname
# kasuzuki のユーザーID、グループID、所属グループを表示する
id kasuzuki
# ディスクや論理ボリュームの構成とマウント先を表示する
lsblk -o NAME,TYPE,MOUNTPOINTS
# AppArmor が有効かを終了ステータスで確認する（0 は有効）
sudo aa-status --enabled
# UFW の稼働状態、既定のポリシー、登録済みのルールを表示する
sudo ufw status verbose
# SSH サーバーの有効な設定からポート番号と root ログインの許可設定を表示する
sudo sshd -T | grep -E '^(port|permitrootlogin) '
# SSH と cron のサービスが稼働しているかを確認する
sudo systemctl is-active ssh cron
```

### 4. 監視スクリプトを確認する

スクリプトはDebian内の `/usr/local/bin/monitoring.sh`に配置しています。表示する項目はOS・CPU・メモリ・ディスク・最終起動日時・LVM・TCP接続数・ログインユーザー数・ネットワーク・sudo実行回数です。

```bash
sudo /usr/local/bin/monitoring.sh
```

`wall`による通知を手動で確認する場合：

```bash
sudo /usr/local/bin/monitoring.sh | sudo wall
```

rootのcron設定を確認する場合：

```bash
sudo crontab -l
sudo journalctl -u cron -b --no-pager
```

本環境では、cronに起動時（`@reboot`）と10分ごと（`*/10 * * * *`）の実行を登録しています。定期通知を止める際は、`sudo crontab -e`で対象行を一時的にコメントアウトできます（`monitoring.sh`自体は変更しません）。

### 5. パスワードとsudoの設定を確認する

```bash
sudo chage -l kasuzuki
sudo chage -l root
sudo grep -Ev '^[[:space:]]*(#|$)' /etc/security/pwquality.conf
sudo visudo -c
sudo ls -l /var/log/sudo/
```

### 6. 提出に関する注意

Gitリポジトリに配置するファイルは `README.md`と `signature.txt`です。仮想ディスク（`.vdi`）本体はGitに含めません。

設定と検証が完了してからVMを正常終了し、**ホストPC側**で仮想ディスクのSHA-1を取得し、その40桁の値を `signature.txt`に記録します。

```bash
sha1sum /path/to/Born2beRoot.vdi
```

署名取得後に仮想ディスクが変更されるとハッシュが変わるため、評価時に一致するよう注意が必要です。評価開始時のスナップショットに関する課題の制約にも従います。

## Resources

### 学んだこと

仮想マシンの建て方やパスワードポリシー、安全に通信する方法などの勉強がメインではあるが、特に重要なのはトレードオフなのではないかと考えてる。
使えるライブラリが複数ある中どうしてこれがいいのか、それぞれのメリットデメリットを説明してどう相手を納得させられるかが重要だと思った。

### 参考文献

Linux | https://wa3.i-3-i.info/word1961.html
サーバー | https://wa3.i-3-i.info/word144.html
SSH | https://wa3.i-3-i.info/word11722.html
sshd | https://wa3.i-3-i.info/word13575.html
daemon | https://wa3.i-3-i.info/word11000.html
パーティション | https://wa3.i-3-i.info/word1724.html
LVM | https://eeengineer.com/linux-lvm-disk-expansion/
APT | https://note.com/genelab_999/n/n6fec3c0523dd
HTTPプロキシ | https://wa3.i-3-i.info/word111626.html
BIOS | https://wa3.i-3-i.info/word12418.html
GRUB | https://wa3.i-3-i.info/word15559.html
IPアドレス | https://wa3.i-3-i.info/word172.html
MACアドレス | https://wa3.i-3-i.info/word173.html
NAT | https://wa3.i-3-i.info/word11978.html
TTY | https://wa3.i-3-i.info/word11668.html

### AIの利用について

ChatGPTを**学習と作業の補助**として使用しました。具体的には、Linux・SSH・LVM・ネットワーク・sudo・PAM・cron・wallなどの用語や仕組みの説明、コマンドと設定ファイルの意味の確認、`monitoring.sh`のCPU使用率計算におけるタイプミスの調査、各設定の検証手順の整理、課題PDFとの要件照合、READMEの構成と文章作成に利用しました。仮想マシン内での設定・コマンド実行・動作確認は自分で行いました。
