* RSSの記事リストが表示できるようになったので、記事の元サイトを開けるようにしましょう。

* ListViewで記事をクリックした時の動作を定義します。
* 一旦、クリックした時に何番目の記事かをメッセージで表示するようにします。
<pre>
        rssListView.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
                final ListView listView = (ListView) parent;
                final RssListItem item = (RssListItem) listView.getItemAtPosition(position);
                final String url = item.getUrl();
                ArticleViewerActivity.launchFrom(MainActivity.this, url);
            }
        });
</pre>
![](images/add_listitem_click/1_.png)
* 仮想端末で動かして、記事をクリックするとメッセージが表示されます。
![](images/add_listitem_click/2_.png)

* 記事の元サイトを表示する画面を作っていきます。
![](images/add_listitem_click/16_.png)
![](images/add_listitem_click/3_.png)
![](images/add_listitem_click/4_.png)
![](images/add_listitem_click/5_.png)
![](images/add_listitem_click/6_.png)
![](images/add_listitem_click/7_.png)
![](images/add_listitem_click/8_.png)
![](images/add_listitem_click/9_.png)
![](images/add_listitem_click/10_.png)
![](images/add_listitem_click/11_.png)
![](images/add_listitem_click/12_.png)
![](images/add_listitem_click/13_.png)
![](images/add_listitem_click/14_.png)
![](images/add_listitem_click/15_.png)