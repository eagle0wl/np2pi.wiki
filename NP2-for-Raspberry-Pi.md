Raspbian 上で動く PC-9801 エミュレータ [Neko Project II](http://www.yui.ne.jp/np2/) です。
[Dispmanx バックエンドの SDL](https://github.com/vanfanel/SDL12-kms-dispmanx) を使うことを想定しています。

NP2 の SDL 版をベースに、以下のような変更を加えています。
* ARM アセンブリコードの組み込み（i286a コア、wince/arm 以下のルーチン）
* マウス対応
* 日本語キーボード対応

### ビルド方法
1. ファームウェアの更新

   2013-11-07 以降のバージョンが必要です（たぶん）。

        $ sudo apt-get install rpi-update
        $ sudo rpi-update

2. SDL12-kms-dispmanx のインストール

        $ sudo apt-get install libasound2-dev
        $ git clone -b np2pi https://github.com/irori/SDL12-kms-dispmanx.git
        $ cd SDL12-kms-dispmanx
        $ ./MAC_ConfigureDISPMANX.sh
        $ make && sudo make install

3. SDL_ttf のインストール

        $ wget http://www.libsdl.org/projects/SDL_ttf/release/SDL_ttf-2.0.11.tar.gz
        $ tar xzf SDL_ttf-2.0.11.tar.gz
        $ cd SDL_ttf-2.0.11
        $ ./configure && make && sudo make install

4. np2pi のコンパイル

        $ git clone https://github.com/irori/np2pi.git
        $ cd np2pi/sdl
        $ make -f makefile.rpi

   実行ファイル np2pi/bin/np2 が生成されます。

### 実行方法
まず、メニュー用のフォントを用意します。（実機フォントデータ (FONT.ROM) が無い場合はエミュレーション環境内でもこのフォントが使われます。）
フォントは np2 を実行するときのディレクトリに default.ttf という名前で置きます。例えばさざなみフォントを使う場合は以下のようにすれば良いでしょう。

    $ sudo apt-get install ttf-sazanami-gothic
    $ ln -s /usr/share/fonts/truetype/sazanami/sazanami-gothic.ttf default.ttf

準備ができたら np2 を実行します。X のターミナルからではなく、startx 実行前のコンソールから実行して下さい。

起動後、マウスの中クリックか F11 キーでメニューが開きます。

終了すると設定が np2.cfg に書き込まれます。
キーボードは初期設定では日本語配列として認識するようになっているので、英語配列のキーボードを使っている場合は、np2.cfg 中の `keyboard=106` を `keyboard=101` に書き換えてください。

詳しい使い方は[本家のマニュアル](http://www.retropc.net/yui/np2help.html)を参照してください。