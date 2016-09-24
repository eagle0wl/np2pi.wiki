NP2 for Raspberry Piのforkです。
[https://github.com/irori/np2pi/wiki/NP2-for-Raspberry-Pi](https://github.com/irori/np2pi/wiki/NP2-for-Raspberry-Pi)

SDL版でビルドした場合、コマンドライン引数によるディスクイメージの指定ができなかったため対応しました。 この変更により、RetroPie上で動作するEmulationStationにPC-98を追加することが出来ます。

カレントディレクトリをnp2pi本体があるディレクトリに指定して実行しないと、BIOSイメージなどの外部ファイルのロードに失敗します。 つまり、以下の実行方法では外部ファイルのロードに失敗してしまい、貧相な画面になります。 
`$ cd ~ $ /opt/retropie/emulators/np2pi/np2 ~/bio_100.hdi`

以下のコードは正常起動します。 
`$ cd /opt/retropie/emulators/np2pi/np2 $ ./np2 ~/bio_100.hdi`

この辺はシェルスクリプトを書くなりして対処してください。

RetroPieのカスタマイズに興味があるのであれば、私のブログで紹介しています。

RetroPie カテゴリーの記事一覧 - ど～もeagle0wlです（再）
[http://eagle0wl.hatenadiary.jp/archive/category/RetroPie](http://eagle0wl.hatenadiary.jp/archive/category/RetroPie)