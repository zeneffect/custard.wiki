## display flex の基本

display flex は以下のような CSS の設定があり、これを要素に指定することにより、その要素の子要素の配置をかなり細かく指定することができ、使いこなせば便利です。

```css
.ds-flex-sample {
  display: flex;
  flex-direction: column; // 要素を並べる方向。デフォルトは row で横並び、column は縦並び
  justify-contents: flex-end; // 揃える位置。デフォルトは flex-start で開始点寄せ
  align-items: center; // flex-direction と交差する軸の揃え位置。デフォルトは flex-start で上揃え
}
```

display flex について詳しくは以下のサイトに譲ります。

フレックス関連
http://liginc.co.jp/web/html-css/css/21024

ウィンドウズのフレックス
http://msdn.microsoft.com/ja-jp/library/ie/hh673531(v=vs.85).aspx

気をつけて欲しいのは、ウィンドウズでは `justify-contents: space-around` が使えないという点です。

## CSS プリセット

プリセットは以下のようなシンタックスになっています。

    .ds-flex-arg[-align-items][-flex-wrap]

最初の arg は flex-direction と justify-contents の組み合わせを一意に現す、以下のキーワードを入れます。

* left   == flex-direction: row; justify-contents: flex-start;
* center == flex-direction: row; justify-contents: center;
* right  == flex-direction: row; justify-contents: flex-end;
* space  == flex-direction: row; justify-contents: space-between;
* around == flex-direction: row; justify-contents: space-around;
* top    == flex-direction: column; justify-contents: flex-start;
* middle == flex-direction: column; justify-contents: center;
* bottom == flex-direction: column; justify-contents: flex-end;
* column-space  == flex-direction: column; justify-contents: space-between;
* column-around == flex-direction: column; justify-contents: space-around;

次の [-align-items] は、align-items の設定値を入れますが、flex-start, flex-end はそれぞれ、start, end と省略します。
[-flex-wrap] は、flex-wrap の設定値を入れます。[-align-items], [-flex-wrap] は片方または双方省略することが出来ます。

プリセットの一部とスタイルのイメージは以下の通りです。

### 横並び系

#### 横並び基本形

    .ds-flex

![ds-flex](https://github.com/zeneffect/custard/wiki/images/ds-flex.jpg)

#### 横並び左右センター合わせ

    .ds-flex-center

![ds-flex-center](https://github.com/zeneffect/custard/wiki/images/ds-flex-center.jpg)

#### 横並び右寄せ

    .ds-flex-right

![ds-flex-right](https://github.com/zeneffect/custard/wiki/images/ds-flex-right.jpg)

#### 横並びジャスティファイ

    .ds-flex-space

![ds-flex-space](https://github.com/zeneffect/custard/wiki/images/ds-flex-space.jpg)

#### 横並び均等割

    .ds-flex-around

![ds-flex-around](https://github.com/zeneffect/custard/wiki/images/ds-flex-around.jpg)

#### 横並び左寄せ上下センター

    .ds-flex-left-center

![ds-flex-left-center](https://github.com/zeneffect/custard/wiki/images/ds-flex-left-center.jpg)

#### 横並び左右センター上下センター

    .ds-flex-center-center

![ds-flex-center-center](https://github.com/zeneffect/custard/wiki/images/ds-flex-center-center.jpg)

#### 横並び右寄せ上下センター

    .ds-flex-right-center

![ds-flex-right-center](https://github.com/zeneffect/custard/wiki/images/ds-flex-right-center.jpg)

#### 横並びジャスティファイ上下センター

    .ds-flex-space-center

![ds-flex-space-center](https://github.com/zeneffect/custard/wiki/images/ds-flex-space-center.jpg)

#### 横並び均等割上下センター

    .ds-flex-around-center

![ds-flex-around-center](https://github.com/zeneffect/custard/wiki/images/ds-flex-around-center.jpg)

#### 横並び左寄せ下合わせ

    .ds-flex-left-end

![ds-flex-left-end](https://github.com/zeneffect/custard/wiki/images/ds-flex-left-end.jpg)

#### 横並び左右センター下合わせ

    .ds-flex-center-end

![ds-flex-center-end](https://github.com/zeneffect/custard/wiki/images/ds-flex-center-end.jpg)

#### 横並び右寄せ下合わせ

    .ds-flex-right-end

![ds-flex-right-end](https://github.com/zeneffect/custard/wiki/images/ds-flex-right-end.jpg)

#### 横並びジャスティファイ下合わせ

    .ds-flex-space-end

![ds-flex-space-end](https://github.com/zeneffect/custard/wiki/images/ds-flex-space-end.jpg)

#### 横並び均等割下合わせ

    .ds-flex-around-end

![ds-flex-around-end](https://github.com/zeneffect/custard/wiki/images/ds-flex-around-end.jpg)

### 縦並び系

#### 縦並び基本形

    .ds-flex-top

![ds-flex-top](https://github.com/zeneffect/custard/wiki/images/ds-flex-top.jpg)

#### 縦並び上合わせ左右センター

    .ds-flex-top-center

![ds-flex-top-center](https://github.com/zeneffect/custard/wiki/images/ds-flex-top-center.jpg)

#### 縦並び上合わせ右寄せ

    .ds-flex-top-end

![ds-flex-top-end](https://github.com/zeneffect/custard/wiki/images/ds-flex-top-end.jpg)

#### 縦並び上下センター左寄せ

    .ds-flex-middle

![ds-flex-middle](https://github.com/zeneffect/custard/wiki/images/ds-flex-middle.jpg)

#### 縦並び上下センター左右センター

    .ds-flex-middle-center

![ds-flex-middle-center](https://github.com/zeneffect/custard/wiki/images/ds-flex-middle-center.jpg)

#### 縦並び上下センター右寄せ

    .ds-flex-middle-end

![ds-flex-middle-end](https://github.com/zeneffect/custard/wiki/images/ds-flex-middle-end.jpg)

#### 縦並び下合わせ左寄せ

    .ds-flex-bottom

![ds-flex-bottom](https://github.com/zeneffect/custard/wiki/images/ds-flex-bottom.jpg)

#### 縦並び下合わせ左右センター

    .ds-flex-bottom-center

![ds-flex-bottom-center](https://github.com/zeneffect/custard/wiki/images/ds-flex-bottom-center.jpg)

#### 縦並び下合わせ右寄せ

    .ds-flex-bottom-end

![ds-flex-bottom-end](https://github.com/zeneffect/custard/wiki/images/ds-flex-bottom-end.jpg)

#### 縦並びジャスティファイ左寄せ

    .ds-flex-column-space

![ds-flex-column-space](https://github.com/zeneffect/custard/wiki/images/ds-flex-column-space.jpg)

#### 縦並びジャスティファイ左右センター

    .ds-flex-column-space-center

![ds-flex-column-space-center](https://github.com/zeneffect/custard/wiki/images/ds-flex-column-space-center.jpg)

#### 縦並びジャスティファイ右寄せ

    .ds-flex-column-space-end

![ds-flex-column-space-end](https://github.com/zeneffect/custard/wiki/images/ds-flex-column-space-end.jpg)

#### 縦並び均等割左寄せ

    .ds-flex-column-around

![ds-flex-column-around](https://github.com/zeneffect/custard/wiki/images/ds-flex-column-around.jpg)

#### 縦並び均等割左右センター

    .ds-flex-column-around-center

![ds-flex-column-around-center](https://github.com/zeneffect/custard/wiki/images/ds-flex-column-around-center.jpg)

#### 縦並び均等割右寄せ

    .ds-flex-column-around-end

![ds-flex-column-around-end](https://github.com/zeneffect/custard/wiki/images/ds-flex-column-around-end.jpg)
