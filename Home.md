書籍「わかばちゃんと学ぶGit使い方入門」 のサポートページです。

ここでは主にSSH設定方法を解説します。

# SSHの設定方法

大まかな流れは次のとおりです。

* ①公開鍵と秘密鍵を作る。
* ③秘密鍵を自分のパソコンに登録する。
* ②公開鍵はGitHubへ登録する。
* ④SSH接続できることを確認する。

*SSH・・・Secure Shell（セキュアシェル）の略。離れた場所にあるコンピュータと通信するための方法のひとつ。SSHを使うと、すべての通信が暗号化され、第三者に簡単には解読できないようになる。


魔王教授：
WindowsとMacで操作方法が異なるぞ。

## Windows版

Windows版は準備中です。Mac版を参考にしてください。

## Mac版

魔王教授：
Mac版は、コマンド操作*で進めていくぞ。

わかばちゃん：
え〜！？　クリック操作じゃできないの！？

魔王教授：
短い英単語を書いてあるとおりに打ち込むだけだから、一緒に頑張ろう！

※コマンド操作について、詳しくは「ふろく：コマンド操作に挑戦！」で解説しています。


### 公開鍵・秘密鍵を作ろう

最初に、コマンド操作をするための画面を立ち上げましょう。

SourceTreeを開きます。

![image](https://github.com/elmas3/pull-request-practice/assets/188741/0e13bfd6-8799-4ea5-b0cb-46d045ce2eea)

画面右上の「端末」をクリックします。

次のような画面が開きます。以降、この画面をターミナルと呼びます。
背景は白いこともあります。

![image](https://github.com/elmas3/pull-request-practice/assets/188741/cc06531f-720d-4224-b40f-23c8a36fcd22)

それでは、公開鍵と秘密鍵を作りましょう。この2つの鍵は、同時に作ります。
次のコマンドを入力しましょう。最後にエンターキーを押して実行します。

```
$ ssh-keygen -t ed25519 -C ""
```

![image](https://github.com/elmas3/pull-request-practice/assets/188741/7a89354e-fb80-4da5-874b-ad14735e820a)

※「ed25519」というのは、署名方式暗号方式のひとつです。2023年現在、GitHubで推奨されている方法です。

エルマスさん：
頭の「$」マークは、実際には入力しなくていいわよ。「これはコマンドラインですよ」という意味で表記しているだけなの。


「パスフレーズを入力してください（Enter passphrase）」と言われますが、何も打ち込まずエンターを押していきます。
※今回は入門なのでパスフレーズは指定しませんが、業務で使う場合は設定しましょう。

```
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/soudaminato/.ssh/id_ed25519): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /Users/wakabachan/.ssh/id_ed25519.
Your public key has been saved in /Users/wakabachan/.ssh/id_ed25519.pub.
The key fingerprint is:
SHA256:A2Ni24vQqBjMnESnQhzi/G1AK8nWeLdwq4qAg/KZaYo user@wakaba-iMac.local
The key's randomart image is:
+--[ED25519 256]--+
|o+.o             |
|B.B .            |
|.@ *oo+          |
|B =+*=oo         |
|.=+o=o. S        |
|+o .o. . .       |
|O  .. .          |
|=oo+             |
|E+=              |
+----[SHA256]-----+
```

このように記号で作られた不思議な絵が表示されれば、鍵の作成は成功です。

これで
* 　秘密鍵　~/.ssh/id_ed25519
* 　公開鍵　~/.ssh/id_ed25519.pub

が作成されました。

わかばちゃん：「pub」がついているほうが、公開鍵ね（publicの略）。

魔王教授：そうだ。この公開鍵をGitHubに登録し、秘密鍵は自分のパソコンの中だけに持っておくんだ。

## 鍵ができたか確認しよう

鍵がちゃんと作成されたか確認します。

ホームディレクトリの「.ssh」というフォルダの中に入っているファイル一覧を表示する

```
$ ls ~/.ssh
　id_ed25519      id_ed25519.pub
```


素晴らしい！
秘密鍵（id_ed25519）と公開鍵（id_ed25519.pub）が、「.ssh」というフォルダ内に存在していることがわかります。

## 秘密鍵をパソコンに登録しよう

さて、無事に鍵ができましたが、実は鍵を作っただけでは通信できません。
「SSHで通信するときには、この秘密鍵を使ってね」とパソコンに教えてあげる必要があります。

次のコマンドで、秘密鍵のありかを教えてあげましょう。

```
$ ssh-add ~/.ssh/id_ed25519
```

## 公開鍵をGitHubに登録しよう

まず、次のコマンドで公開鍵をコピーします。

```
$ pbcopy < ~/.ssh/id_ed25519.pub
```

魔王教授：この公開鍵の中身をコピーして、GitHubに登録するぞ。

わかばちゃん：じゃあ、マウスでコピー & ペーストして……

魔王教授：ストップ！　手でコピーすると、いらないスペースが混じってしまったり、1文字コピーし忘れたりしてしまうかもしれないぞ。確実なのは pbcopy コマンドでコピーする方法だ。


ブラウザでGithubを開きます。右上の自分のアイコンをクリックし「Settings①」→「SSH and GPG keys②」を開きます。 [https://github.com/settings/keys](https://github.com/settings/keys)