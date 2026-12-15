# Verification · 検証方法 · 核验方法

[English (US)](#english-us) · [日本語](#日本語) · [简体中文](#简体中文)

## English (US)

[Download the signed first edition](https://github.com/Kinphonic/.github/archive/680b042d22124b61227762c50801df1d041d2c34.zip) · [680b042](https://github.com/Kinphonic/.github/commit/680b042d22124b61227762c50801df1d041d2c34)

The supplements for [0.8.0 through 1.0.0-rc.2](supplement-rc2.tsv) and [1.0.0-rc.3 through 1.0.0-rc.5](supplement-rc5.tsv) use the same digest method. Both are unsigned. Run the original checks below inside the extracted first edition.

The first edition covers six public pages, these instructions and [twelve snapshot digests](snapshots.tsv). Use an unchanged download with LF line endings. Run the commands below from the repository root with OpenSSL 3 and GNU coreutils. The optional final command verifies the timestamp using the Debian/Ubuntu CA bundle path. Retain an independent copy of the signed manifest and public key. The edition-specific Ed25519 key checks consistency with that copy. It does not certify anyone’s legal identity, establish a date or prove originality.

Only someone with the corresponding private snapshot can reproduce a source digest. For each tracked blob in Git’s recursive tree order, concatenate the ASCII file mode, NUL, raw relative path, NUL, ASCII decimal byte count, NUL, then the unmodified blob bytes. SHA-256 covers that entire stream. The recorded date is the UTC commit date. No working files or Git author information enter the calculation.

## 日本語

[署名済みの初版をダウンロード](https://github.com/Kinphonic/.github/archive/680b042d22124b61227762c50801df1d041d2c34.zip) · [680b042](https://github.com/Kinphonic/.github/commit/680b042d22124b61227762c50801df1d041d2c34)

[0.8.0 から 1.0.0-rc.2 までの追補](supplement-rc2.tsv)と [1.0.0-rc.3 から 1.0.0-rc.5 までの追補](supplement-rc5.tsv)は、いずれも同じ方法でハッシュ値を計算した未署名の記録です。下記のコマンドは初版を展開したディレクトリで実行してください。

初版の対象は公開ページ 6 件、この説明、[12 版のハッシュ値](snapshots.tsv)です。改行が LF の未変更ファイルを使用し、リポジトリの最上位で OpenSSL 3 と GNU coreutils を使って下のコマンドを実行します。署名済み一覧と公開鍵は別の場所にも保管してください。最後の行は任意です。Debian/Ubuntu の CA 証明書を使ってタイムスタンプを検証します。初版専用の Ed25519 鍵で、保管した記録との整合性を確認できます。本人の身元、日付、独創性を証明するものではありません。

ソースの照合には対応する非公開版が必要です。Git ツリーの再帰的な走査順で、各ファイルのモード（ASCII）、NUL、相対パスの生バイト、NUL、バイト数（ASCII 十進表記）、NUL、元のファイルの全バイトを連結し、全体の SHA-256 を計算します。日付は UTC のコミット日です。作業用ファイルやコミットの著者情報は含みません。

## 简体中文

[下载签名初版](https://github.com/Kinphonic/.github/archive/680b042d22124b61227762c50801df1d041d2c34.zip) · [680b042](https://github.com/Kinphonic/.github/commit/680b042d22124b61227762c50801df1d041d2c34)

[0.8.0 至 1.0.0-rc.2 的补充记录](supplement-rc2.tsv)与[1.0.0-rc.3 至 1.0.0-rc.5 的补充记录](supplement-rc5.tsv)均沿用相同的校验算法，未单独签名。下方命令核验初版文件，请在下载并解压的初版目录中运行。

初版清单覆盖六个公开页面、本说明和[十二个版本的校验值](snapshots.tsv)。使用保留 LF 换行的原始文件，在仓库根目录用 OpenSSL 3 和 GNU coreutils 执行下方命令。请在独立位置留存签名清单和公钥。最后一条命令可选，使用 Debian/Ubuntu 的 CA 证书路径验证时间戳。初版专用的 Ed25519 公钥可核对内容与留存副本是否一致，不能证明法定身份、创作时间或首创性。

核对源码需要持有对应的私有版本。按 Git 树递归顺序，对每个受版本控制的文件依次拼接 ASCII 文件模式、NUL、相对路径原始字节、NUL、ASCII 十进制字节数、NUL 和原始文件字节，对完整字节流计算 SHA-256。日期取 UTC 提交日。计算不读取未提交的文件，也不包含 Git 作者元数据。

```sh
openssl pkeyutl -verify -pubin -inkey record/edition-1.pem -rawin -in record/SHA256SUMS -sigfile record/edition-1.sig
sha256sum -c record/SHA256SUMS
openssl ts -verify -data record/SHA256SUMS -in record/edition-1.tsr -CAfile /etc/ssl/certs/ca-certificates.crt
```
