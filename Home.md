## はじめに
NP2 for Raspberry Piのforkです。  
https://github.com/irori/np2pi/wiki/NP2-for-Raspberry-Pi

## 主な変更
SDL版でビルドした場合、コマンドライン引数によるディスクイメージの指定ができなかったため対応しました。 この変更により、RetroPie上で動作するEmulationStationにPC-98を追加することが出来ます。  

### 既知の問題
カレントディレクトリをnp2pi本体があるディレクトリに指定して実行しないと、BIOSイメージなどの外部ファイルのロードに失敗します。 つまり、以下の実行方法では外部ファイルのロードに失敗してしまい、FONT.ROMもロードされず漢字ROMなフォントが出ません。   
```$ cd ~ ```  
```$ /opt/retropie/emulators/np2pi/np2 ~/bio_100.hdi```  

以下のコードは正常起動します。   
```$ cd /opt/retropie/emulators/np2pi/np2```  
```$ ./np2 ~/bio_100.hdi```  

この辺はシェルスクリプトを書くなりして対処してください。  

## コマンドライン引数の仕様
`$ ./np2 [diskimage]...`  

diskimage(例：bio_100.hdi)は複数指定できます。拡張子でFDD(最大2ドライブ), SASI/IDE(最大2ドライブ), SCSI(最大4ドライブ)のいずれかを認識してマウントします。各ドライブ0番から順にマウントするので、SCSI#0、SCSI#2にマウントさせたいが、SCSI#1にはマウントさせたくないといったケースにはコマンドライン引数からは対応していません。  

## リンク
RetroPieのカスタマイズに興味があるのであれば、私のブログでも紹介しています。よろしければご覧ください。  

RetroPie カテゴリーの記事一覧 - ど～もeagle0wlです（再）  
http://eagle0wl.hatenadiary.jp/archive/category/RetroPie