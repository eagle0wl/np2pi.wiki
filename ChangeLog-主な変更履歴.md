np2piは、SDL版でビルドした場合、コマンドライン引数によるディスクイメージの指定ができなかったため対応しました。
RetroPie上で動作するEmulationStationにPC-98を追加することが出来ます。

カレントディレクトリをnp2pi本体があるディレクトリに指定して実行しないと、BIOSイメージなどの外部ファイルのロードに失敗します。
つまり、以下の実行方法では外部ファイルのロードに失敗してしまい、貧相な画面になります。
$ cd ~
$ /opt/retropie/emulators/np2pi/np2 ~/bio_100%.hdi

以下のコードは正常起動します。
$ cd /opt/retropie/emulators/np2pi/np2
$ ./np2 /tmp/hoge.hdi

この辺はシェルスクリプトを書くなりして対処してください。