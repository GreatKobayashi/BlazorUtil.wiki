## How To Use

例
```
<ScrollInput Items="_items" />

@code {
    private string[] _items = ["item1", "item2", "item3", "item4"];
}
```

基本的にはスマホで操作することを想定している

PC操作の場合はホイール等で選択を変えることになる、、

* 必須プロパティ
  * Items
    * 表示・選択する項目群

* オプション
  * SelectedItem
    * 初期表示時に選択している項目　設定なしで一つ目の項目になる　変更があるとSelectedItemChangedが呼ばれる<br>
      bind可能
  * SelectedItemChanged
    * bind用プロパティ<br>
      ラッパーコンポーネントを作成する場合はbindし直すのではなくこれを親に渡すように実装する必要があるため注意

* 見た目用プロパティ
  * ItemClass
    * 項目の見た目を変えたいならここにクラス名を設定する<br>
      Bootstrap以外のクラス(自作クラス含む)を設定する場合はdeepの指定を行う必要がある<br>
      https://learn.microsoft.com/ja-jp/aspnet/core/blazor/components/css-isolation?view=aspnetcore-10.0
  * FondSize
  * LineHeight
    * 倍率であることに注意
  * ContainerHeight
    * 表示される項目数
      2を指定した場合、上の項目と下の項目が見切れる形となる
  * ChangeSmooth
    * bindしたSelectedItemをスクリプトから変更したときの表示の切り替え
  * Loop
    * 項目のループ有無

## コードについて

特にJS部分なんですが、**並大抵のことでは表示崩れ、選択のずれが起きないようにしています**  
（自分がモーダルダイアログ内に配置したいと思い、それに対応する過程の副産物です、、）

とりあえず色々いじれるようプロパティを追加していますが、厳密に検証は行っていないので普通に動かない可能性あり

その場合はご一報ください

それかコードみて修正してください