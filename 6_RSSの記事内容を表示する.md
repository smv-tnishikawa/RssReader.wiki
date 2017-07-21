#### RSSの記事リストが表示できるようになったので、記事の元サイトを開けるようにしましょう。 ####

* MainAvtivityでListViewで記事をクリックした時の動作を定義します。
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

#### 記事の元サイトを表示する画面を作っていきます。 ####
* MainActivityのあるディレクトリで、New -> Activity -> Gallaryを選択します。
![](images/add_listitem_click/16_.png)
* Empty Activity を選択します。
![](images/add_listitem_click/3_.png)
* Activity Name に ArticleViewerActivity と入力して作成します。
![](images/add_listitem_click/4_.png)
* ArticleViewerActivityが作成されます。
![](images/add_listitem_click/5_.png)
* ArticleViewerActivityのlayoutファイルを開き、ブラウザのような機能を持ったWebViewを貼り付けます。
![](images/add_listitem_click/6_.png)
* DesignタブからTextタブに切り替えて、WebViewが画面全体に配置されるよう修正します。
<pre>
    &lt;WebView
        android:id="@+id/article_web_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent" /&gt;
</pre>
![](images/add_listitem_click/7_.png)

* ArticleViewerActivityに戻って、WebViewを初期化するinitArticleWebViewメソッドを追加します。
* WebView自体はarticleWebViewとして、フィールド変数に保持しておきます。
<pre>
    @SuppressLint("SetJavaScriptEnabled")
    private void initArticleWebView() {
        articleWebView = (WebView) findViewById(R.id.article_web_view);
        //リンクをタップしたときに標準ブラウザを起動させない
        articleWebView.setWebViewClient(new WebViewClient());
        //jacascriptを許可する
        articleWebView.getSettings().setJavaScriptEnabled(true);
    }
</pre>
![](images/add_listitem_click/8_.png)
* ArticleViewerActivityの画面へ遷移してくるためにlaunchFromメソッドを用意しておきます。
* launchFromメソッドで遷移する際に遷移元からURLを受け取れるようIntentにURLをセットしています。
<pre>
    private static final String ArticleUrl= "ARTICLE_URL";
    
    ...
    
    public static void launchFrom(Activity activity , String url){
        Intent intent = new Intent(activity.getApplicationContext(),ArticleViewerActivity.class);
        intent.putExtra(ArticleUrl , url);
        activity.startActivity(intent);
    }
</pre>
![](images/add_listitem_click/10_.png)
* onCreateメソッドないに遷移元から渡されたURLを受け取る処理を追加します。
<pre>
        final Intent receiveIntent = getIntent();
        final String articleUrl = receiveIntent.getStringExtra(ArticleUrl);
        articleWebView.loadUrl(articleUrl);
</pre>
![](images/add_listitem_click/18_.png)

* MainActivityに戻って、記事をクリックした時にメッセージを表示していたコードをArticleViewerActivityに遷移するコードに変更します。
* 一旦、どの記事をクリックしてもGoogleのサイトが開くようにします。
<pre>
     ArticleViewerActivity.launchFrom(MainActivity.this,"https://www.google.co.jp/");
</pre>
![](images/add_listitem_click/11_.png)
* 仮想端末で実行して、記事をクリックするとGoogleのサイトが表示されます。
![](images/add_listitem_click/12_.png)

#### RSSのデータから記事のURLを取得しておき、クリックした記事のURLをArticleViewerActivityで開くようにしていきます。 ####
* RssListItemに記事のURLを扱えるようにフィールド変数とメソッドを追加します。
<pre>
　　private String url;
　　
　　...

    public String getUrl() {
        return url;
    }

    public void setUrl(String url) {
        this.url = url;
    }
</pre>
![](images/add_listitem_click/13_.png)

* RssParserでRSSから記事のURLを取得する処理を追加します。
<pre>
                        case "link":
                            if (rssListItem != null) {
                                rssListItem.setUrl(text);
                                text = null;
                            }
                            break;
</pre>
![](images/add_listitem_click/14_.png)

* MainActivityでArticleViewerActivityに遷移する際に記事のURLを渡す用に修正します。
<pre>
            public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
                final ListView listView = (ListView) parent;
                final RssListItem item = (RssListItem) listView.getItemAtPosition(position);
                final String url = item.getUrl();
                ArticleViewerActivity.launchFrom(MainActivity.this, url);
            }
</pre>
![](images/add_listitem_click/17_.png)

* 仮想端末で実行して、記事をクリックすると、その記事のサイトが表示されます。
![](images/add_listitem_click/15_.png)