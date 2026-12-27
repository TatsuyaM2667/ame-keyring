# ame-keyring

Small Secret Service (org.freedesktop.secrets) provider.

鍵束(org.freedesktop.secrets)。アプリが API キー・パスワードをしまう Secret Service(gnome-keyring の代わり)。

- 動くところ: D-Bus のある Linux(glibc / musl)・FreeBSD
- 1 つのことだけをして、標準入出力でやりとりします(Unix の考え方)。どのデスクトップ・スクリプト・バーからも使えます。[SeoritsuOS](https://github.com/TatsuyaM2667/SeoritsuOS)(旧名 ame-shell)から切り出したもので、SeoritsuOS は要りません。

## 使い方

```text
ame-keyring: 鍵束(org.freedesktop.secrets、freedesktop の Secret Service)。gnome-keyring の代わり。

  ame-keyring            セッションの D-Bus で org.freedesktop.secrets を持ち、止めるまで動く
                         (ほかのものが持っていれば何もせずに終わる)
  ame-keyring list       しまってあるものの名前と属性(秘密そのものは出さない)

Zed などのアプリが API キー・パスワードをここにしまう(libsecret / oo7 が使う D-Bus の口)。
中身は $XDG_DATA_HOME/ame-shell/keyring/login.keyring に XChaCha20-Poly1305 で暗号化して置く(src/lib/secretstore.zig)。
鍵は同じ場所の master.key(0600、初回に作る)。ファイルを持ち出されたり、ほかの人に読まれたりするのは防ぐが、
このユーザーとして動くプログラムからは読める(ログインのパスワードで解錠する鍵束と違い、いつも開いている)。
やりとりは "plain"(暗号化しない受け渡し。同じユーザーのセッションの D-Bus の中だけ)。鍵束は 1 つ(login、別名 default)。
```

## 入れ方

Arch Linux(AUR):

```sh
yay -S ame-keyring-git
```

ほかの OS(ソースから):

```sh
git clone https://github.com/TatsuyaM2667/ame-keyring.git && cd ame-keyring
zig build -Doptimize=ReleaseSafe   # zig-out/bin/ame-keyring
zig build test
zig build -Doptimize=ReleaseSafe --prefix ~/.local   # ~/.local/bin に入れる
```

- 作るのに要るもの: Zig 0.13
- 開発用のパッケージ: Debian・Ubuntu: libdbus-1-dev pkgconf / Fedora: dbus-devel / Alpine: dbus-dev pkgconf / FreeBSD: dbus pkgconf

## 部品として組み込む

コマンドとして呼ぶほかに、Zig 0.13 のプロジェクトの依存に入れて、一緒に作れます。

```sh
zig fetch --save git+https://github.com/TatsuyaM2667/ame-keyring
```

```zig
const dep = b.dependency("ame-keyring", .{ .target = target, .optimize = optimize });
b.installArtifact(dep.artifact("ame-keyring")); // コマンドを自分のものと一緒に入れる
exe.root_module.addImport("ame-keyring", dep.module("ame-keyring")); // 中の部品(secretstore)を @import("ame-keyring") で使う
```

## このリポジトリについて

正本は SeoritsuOS の `src/cmd/ame-keyring.zig` です。このリポジトリは `scripts/split-repos.sh` が生成して同期しています。直したいところがあれば SeoritsuOS の方へお願いします。

ライセンス: GPL-3.0(SeoritsuOS と同じ)
