## CCS (Code Composer Studio)

(ページのテキストが溜まってきたら後で分割する)
バージョン3と4がある．
どっちもインストールは（何にも知らなくても言われたとおりにやれば微妙に難儀したような気もするが）
難しくなかった気がする．
単純に信号処理なプログラムを書く場合，データを簡単にグラフ化したいという要望があると思うので，
それを簡単に行うという意味では TI の DSP 使うかどうかに関わらずそれなりに使える．
3と4は UI は違うが出来ることに違いは無さそう．

### DSP / BIOS の有無

DSP / BIOS を使わないなら CCS を入れずに cgtools (Code Generation Tools)
を入れて CUI でコンパイラとかリンカを使うというのも有り．
DSP / BIOS を使うなら CCS から設定いじったほうが分かりやすい気がする．
ただ DSP/BIOS をデバッグする際には jtag emulator とかつながってる状態が必要っぽいので
ブツが無いときはデバッグできないという問題がある．
なので DSP / BIOS を使う場合でもアプリケーションのアルゴリズムだけは分離して
デバッグできるような環境を作っておくとよさげ．
音関係のプログラムなら PC 上の wave でも読みこんでグラフでも
表示できるようにしとけばそれなりに使える．
また処理したデータをなんらかのファイルに書き出して，
あとで何かに使えるようにしておくのも吉．

### コンパイラバージョン

CCS3.3 インストールした時についてた cgtools は 6.0.8 だったけど，
120日?くらい（2009年9月?）したらコンパイラが期限切れたとか言ってくるので
cgtools 単体の 6.0.12 を入れて環境変数 C6000C_DIR にそのパスを入れてバー
ジョンアップした．
同時期に CCS4 をインストールしたら cgtools は 6.1.9 だった．

普通に CCS を使ってる時は cl6x.exe を呼んでるように見えるけど，
どーもパスの雰囲気的には CCS3.3 も CCS4 もシミュレーション時に gcc を
使ってるのかもしれない．

#### CCS3

H:\Documents and Settings\karo>H:\CCStudio_v3.3\bin\utilities\sim\gcc\bin\gcc.exe --version
gcc.exe (GCC) 3.4.4 (mingw special)
Copyright (C) 2004 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

#### CCS4

H:\Documents and Settings\karo>"H:\Program Files\Texas Instruments\ccsv4\simulation\bin\components\photon\gcc\bin\gcc.exe" --version
gcc.exe (GCC) 3.4.4 (mingw special)
Copyright (C) 2004 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

### ループアンロール
spru187o.pdf によるとループは基本的に `#pragma UNROLL` が指定されているらしい．
それを止めたい場合は `#pragma MUST_ITERATE` に引数書いて for 文の前にでも書いておく。
詳しいことは 6.8.15.* と 6.8.20 に書いてある．

### 新しくプロジェクトを作る際に
初めてビルドする前に PADK.cmd を追加しておく．

### PADK にダウンロードする方法
（基本は \Lyrtech\PADK\doc\pdf の PADK - Users guide.pdf の24ページ目
の「Embedding a DSP application in the flash memory .」を参照）

一応おまけ補足付き

- c672x のシミュレータで CCS を起動してコードをビルドして hoge.out をつくる
- hoge.out を C:\Lyrtech\PADK\bootload\flash\makerom\ にコピー
- `makerom Updater.out hoge.out` して Flash_hoge.out をつくったら
  usbloader 起こして食わして終了
- CCS は自動で usbloader を呼ぶことはない．
  だけど各プロジェクトの各ビルド終了後に任意コマンドを実行できるオプションがあるので，そこに以下の設定をする.

MakeRom.bat は昔 [PADK使うときのバッチファイル](http://d.hatena.ne.jp/karronoli/20090618#1245314793) に書いたやつのコピー．
プロジェクトのビルドで生成されるファイルのパスは規則があるけど，それを
定義している変数は macros.ini にはないのでプロジェクト作成 x ビルドオプション
（Debug と Release 位だろうけど）毎に最初に設定する．
（ hoge.out の hoge はプロジェクト名）

`Build Options` > `General` > `Final Build Steps` `\path\to\MakeRom.bat $(Proj_dir)\Debug\hoge.out`

```bat
rem MakeRom.bat
pushd c:\Lyrtech\PADK\bootload\flash\makerom
copy "%~1" .
echo FLASH_%~nx1
MakeRom.exe Updater.out %~nx1
C:\Lyrtech\PADK\usb\loader\padk_usbloader.exe FLASH_%~nx1
del %~nx1 FLASH_%~nx1 FLASH_%~n1.bin
popd
pause
```

ちなみに makerom ディレクトリ以外で実行しようとしても MakeRom.exe がそれを許してくれない．
それが嫌な場合は makerom ディレクトリごと別にコピーすると良さげ．

----
[インストーラを実行後](http://d.hatena.ne.jp/karronoli/20090608)
POST_INSTALLSHIELD_CONFIGURATION.txt とやらが出てくるので従う．
DSP の石が TMS320C6727BZDH とかいうものは

- 環境変数 CSL3x_ROOT_DIR に `C:\CCStudio_v3.3\C6000` を指定
- `C:\CCStudio_v3.3\bios_5_31_02\packages\ti\rtdx\examples\common\padk6727.cmd`
  を `C:\Lyrtech\PADK\dsp\cmd\padk.cmd` に書く（これをやったか忘れた）
  なにかのパス追加しろってテキストには書いてるけどそのパスないしまあいいかなと．
  `C672x チップ・サポート・ライブラリ（CSL） ` を追加する必要がある（と思われる．）　で，PADK.cmd に下記を追加

```bat
/* CSL library path */
-i"C:\CCStudio_v3.3\C6000\csl_C672x\dsp\lib" <- Configure this path value
/* CSL intc library path */
-i"C:\CCStudio_v3.3\C6000\csl_C672x_intc\dsp\lib" <- Configure this path value
```
