#### RSSリスト画面を作成していきます。 ####

#### ListViewを追加します。 ####
* 画面のlayoutファイルにもともと置かれているTextViewの代わりにリスト表示をしてくれるRecycleViewを追加します。
* DesignタブからTextタブに切り替えて、RecycleViewを追加します。
```xml
    <FrameLayout
        android:id="@+id/content"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1">

        <android.support.v7.widget.RecyclerView
            android:id="@+id/rss_list_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:scrollbars="vertical"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintLeft_toLeftOf="parent"
            app:layout_constraintRight_toRightOf="parent"
            app:layout_constraintTop_toTopOf="parent" />
    </FrameLayout>
```
![](images/rss_list_activity/34_.png)

#### ListViewに表示される項目の管理に必要なRssListAdapterクラスを追加します。 ####
* app/javaの中でMainActivityの入っているディレクトリを選択して右クリックします。
* New -> Java Class と選択します。
![](images/rss_list_activity/5_.png)
* NameにRssListAdapterと入力してOKでクラスを作成します。
![](images/rss_list_activity/33_.png)
![](images/rss_list_activity/6_.png)
* 同じようにしてRssDataクラスも作成しておきます。
![](images/rss_list_activity/38_.png)
* RssListAdapterにRecyclerView.Adapterを継承させます。
![](images/rss_list_activity/35_.png)
* RecyclerView.Adapterを継承させるとエラーが出るので、クリックしてimplements methodsを選択して実装を追加していきます。
![](images/rss_list_activity/36_.png)
![](images/rss_list_activity/37_.png)

#### RecycleViewの１項目分のlayoutファイルを作成します。 ####
* app/res/layoutで右クリックして、New -> Layout resource fileで追加します。
![](images/rss_list_activity/12_.png)
* File nameにrss_list_itemと入力してOKで作成します。
![](images/rss_list_activity/13_.png)
* 作成したlayoutファイルが表示されます。
![](images/rss_list_activity/14_.png)
* ここにTextViewを２つ置いていきます。
![](images/rss_list_activity/15_.png)
* このような感じでTextViewを２つ縦に並んだ状態になります。
![](images/rss_list_activity/16_.png)
* ２つのTextViewにそれぞれtitleTextとsubTextとidをつけます。
![](images/rss_list_activity/17_.png)

#### ListViewの項目を表示する処理を追加します。 ####
* app/java のMainActivityに行って、initListViewメソッドを追加します。
<pre>
private void initListView(){
        final ListView rssListView = (ListView)findViewById(R.id.rss_list_view);

        // リストビューに表示する要素を設定
        final ArrayList<RssListItem> rssListItems = new ArrayList<>();
        for (int i = 0; i < 3; i++) {
            RssListItem item = new RssListItem();
            rssListItems.add(item);
        }

        // 出力結果をリストビューに表示
        RssListAdapter adapter = new RssListAdapter(this, R.layout.rss_list_item, rssListItems);
        rssListView.setAdapter(adapter);
    }
</pre>
![](images/rss_list_activity/18_.png)
* onCreateメソッドでinitListViewメソッドを呼び出すよう修正します。
![](images/rss_list_activity/25_.png)

#### RssListItemにRSSのタイトルと内容を返すメソッドを追加します。 ####
* 一旦、今は適当な値を返すようにしておきます。 
![](images/rss_list_activity/27_.png)

#### RssListAdapterでRssのリストを扱うフィールドを追加します。 ####
![](images/rss_list_activity/28_.png)
* ListViewで項目ごとに処理する内容をgetViewをオーバーライドして記述します。
![](images/rss_list_activity/29_.png)

#### MainActivityの不要な処理を削除します。 ####
* MainActivityに戻って、ListViewを置く際に消したTextViewの処理を消しておきます。
![](images/rss_list_activity/19_.png)
* フィールドに保持していた変数も使わないので消していきます。
![](images/rss_list_activity/20_.png)
* 消した変数も使わないので消していきます。
![](images/rss_list_activity/21_.png)
![](images/rss_list_activity/22_.png)
![](images/rss_list_activity/23_.png)
![](images/rss_list_activity/24_.png)

* ここまでで、エラーもなくなり仮想端末で実行できる状態になっているはずなので実行してみると、このような画面になります。
![](images/rss_list_activity/26_.png)

#### タイトルと内容が同じフォントサイズや文字色なので、変えて行きます。 ####
* app/res/layout/rss_list_item.xmlを開いて、android:textAppearanceにそれぞれスタイルを設定します。
![](images/rss_list_activity/30_.png)
* subTextの方もandroid:textAppearanceにスタイルを設定します。
![](images/rss_list_activity/31_.png)

* もう一度、仮想端末で実行すると、このような画面になります。
![](images/rss_list_activity/32_.png)
