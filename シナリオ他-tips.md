# シナリオ他 tips
この MOD を作る上で見つけた情報などです。

## 3D サウンドの大きさ
[公式](http://bvets.net/jp/edit/formats/route/sound.html)には書かれていないが、3D サウンドの減衰距離は任意に設定できる。
設定するには、サウンドリストファイルの 4 列目に減衰開始距離を書く。省略した場合は`2.0`。
再生される際の音量は、減衰開始距離を`r`m、音源からの距離を`d`m として、`-20 log_10(max(1, d / r))`db となる。
すなわち、減衰開始距離までは最大音量で再生され、遠くなると距離の二乗に比例し小さくなっていく。

## `PutBetween`での変形のされ方
`PutBetween`では、ストラクチャの頂点重心（すべての頂点の平均座標）から左側と右側でそれぞれの起動に沿うよう変形される。拡大縮小はされず、2 つに分けられた頂点集合が左右に平行移動するだけである。
左右対称なストラクチャの場合は中央で分割されるが、そうでない場合は偏ることがあるので注意。

## ストラクチャの描画順序
ストラクチャは、不透明なポリゴンを距離程順に遠いものから描画され、次いで半透明なポリゴンを距離程順に遠いものから描画される。
ここで、透明度にはマテリアルの`Diffuse.Alpha`が用いられる。テクスチャの透明度は関係しない。
また、ひとつのストラクチャ内での描画順序は内部のポリゴン順となり、距離は考慮されないので注意。
同じ距離程のストラクチャではマップファイル内での順となる。

すなわち、以下の構文では
```
0;
Structure['ballast0x'].Put0(0, 3, 2.5);
2.5;
Structure['ballast1x'].Put0(0, 3, 2.5);
0;
Structure['rail0x'].Put0(0, 3, 2.5);
2.5;
Structure['rail1x'].Put0(0, 3, 2.5);
```
以下の順に描画が行われる。
1. `ballast1x`の不透明部分
1. `rail1x`の不透明部分
1. `ballast0x`の不透明部分
1. `rail0x`の不透明部分
1. `ballast1x`の(半)透明部分
1. `rail1x`の(半)透明部分
1. `ballast0x`の(半)透明部分
1. `rail0x`の(半)透明部分

## `Repeater`の配置順序
`Repeater`は、`Begin`または`Begin0`が置かれた距離程の順に、同じ場合はマップファイルで出現する順に、その場で`End`までのストラクチャを配置した場合と同じ挙動をする。

すなわち、次の構文は
```
0;
Repeater['ballast'].Begin0(0, 3, 2.5, 2.5, 'ballast0x', 'ballast1x', 'ballast2x');
5;
Repeater['pole'].Begin0(0, 0, 0.5, 10, 'polex');
0;
Repeater['rail'].Begin0(0, 3, 2.5, 2.5, 'railx');
10;
Repeater['ballast'].End();
Repeater['pole'].End();
Repeater['rail'].End();
```
以下の構文と等価である。
```
0;
Structure['ballast0x'].Put0(0, 3, 2.5);
2.5;
Structure['ballast1x'].Put0(0, 3, 2.5);
5;
Structure['ballast2x'].Put0(0, 3, 2.5);
7.5;
Structure['ballast0x'].Put0(0, 3, 2.5);
0;
Structure['railx'].Put0(0, 3, 2.5);
2.5;
Structure['railx'].Put0(0, 3, 2.5);
5;
Structure['railx'].Put0(0, 3, 2.5);
7.5;
Structure['railx'].Put0(0, 3, 2.5);
5;
Structure['pole'].Put0(0, 0, 0.5);
10;
```
なお、`End()`がない`Repeater`は距離程の最大値から 10 km 先まで配置される。