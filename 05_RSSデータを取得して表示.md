#### Web上にあるRSSデータを取得する処理を作成していきます。 ####
* AndroidではWeb上のデータを取得するような時間のかかる処理は、画面の表示処理などを行っているUIスレッドとは別のスレッドで実行する必要があります。
* そこで、AsyncWebAccessクラスを作成し、AsyncTaskを継承して別スレッドでWeb上からデータ取得を行います。

* AsyncWebAccessクラスを作成します。
![](images/get_rss_data/1_.png)
![](images/get_rss_data/2_.png)
* AsyncWebAccessクラスにAsyncTaskを継承させ、必要なメソッドをオーバーライドします。一旦、中身は空のままにしておきます。
![](images/get_rss_data/3_.png)
```java
public abstract class AsyncWebAccess extends AsyncTask<String, Void, String> {

    @Override
    protected String doInBackground(String... params) {
       return "";
    }

    @Override
    protected abstract void onPostExecute(String result);

}
```

* Androidではアプリからインターネットにアクセスするには、インターネットアクセスのPermissionが必要になります。
* app/manifestsのAndroidManifest.xmlを開き、インターネットアクセスのPermissionを追加しておきます。
```xml
<uses-permission android:name="android.permission.INTERNET" />
```
![](images/get_rss_data/4_.png)

* AsyncWebAccessクラスに戻り、別スレッドで行う処理をdoInBackgroundに実装します。
* 例外処理でゴチャゴチャしてますが、URLを受け取り、そのURLからデータを取得して、データをStringにして返す単純な処理です。
```java
@Override
    protected String doInBackground(String... params) {
        if (params.length <= 0) {
            return "";
        }
        URL url = null;
        try {
            url = new URL(params[0]);
        } catch (MalformedURLException e) {
            e.printStackTrace();
        }
        if (url == null) {
            return "";
        }

        final StringBuilder sb = new StringBuilder();
        HttpURLConnection connection = null;
        BufferedReader reader = null;
        try {
            connection = (HttpURLConnection) url.openConnection();
            reader = new BufferedReader(new InputStreamReader(connection.getInputStream(), "UTF-8"));

            String line;
            while ((line = reader.readLine()) != null) {
                sb.append(line);
            }
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if (reader != null) {
                try {
                    reader.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
            if (connection != null) {
                connection.disconnect();
            }
        }
        return sb.toString();
    }
```
* 別スレッドでの処理終了後に呼ばれるonPostExecuteメソッド内では、取得したRSSからRecycleViewを更新する処理を後で実装します。
* この処理はMainActivity側にまとめておきたいので、AsyncWebAccessクラスを抽象クラスに変更し、
onPostExecuteメソッドは抽象メソッドとして宣言しておきます。
```java
public abstract class AsyncWebAccess extends AsyncTask<String, Void, String> {
    ...
    @Override
    protected abstract void onPostExecute(String result);
}
```
![](images/get_rss_data/5_.png)

* MainActivityに戻って、Rssデータを取得してRecycleViewを更新するrequestRssメソッドをAsyncWebAccessを使って実装します。
* ここではまだ、取得したRSSデータはデバッグログに出力して、RSSデータがちゃんと取得できているか確認できるようにしておきます。
```java
    private void requestRss() {
        final AsyncWebAccess asyncWebAccess = new AsyncWebAccess() {
            @Override
            protected void onPostExecute(String result) {
                Log.d(TAG,result);
            }
        };
        String[] params = {"https://feeds.feedburner.com/hatena/b/hotentry"};
        asyncWebAccess.execute(params);
    }
```
![](images/get_rss_data/6_.png)
* onStartでrequestRssメソッドを呼び出すようにしておきます。
```java
@Override
    protected void onStart() {
        super.onStart();
        requestRss();
    }
```
![](images/get_rss_data/21_.png)
* デバッグログを表示する際にどのクラスのログなのかわかりやすくするためにTAGを宣言しておきます。
```java
    private static final String TAG = MainActivity.class.getSimpleName();
```
![](images/get_rss_data/8_.png)
* 仮想端末で実行してみると、Android MonitorタブのlogcatでMainActivityでログをフィルタすると、このようにRSSデータのログがでます。
![](images/get_rss_data/9_.png)

* RSSデータが取得できたので、データを扱いやすいようにRSSデータからRssListItemの配列を生成するRssParserクラスを作成していきます。
![](images/get_rss_data/10_.png)
* RssParserクラスではXmlPullParserを使用して、parseメソッド内でRSSのXMLを解析してRssListItemを生成し、配列に格納してます。
```java
public class RssParser {
    private static final String TAG = RssParser.class.getSimpleName();

    private XmlPullParser parser;

    public RssParser() {
        XmlPullParserFactory factory;
        try {
            factory = XmlPullParserFactory.newInstance();
            factory.setNamespaceAware(true);
            this.parser = factory.newPullParser();
        } catch (XmlPullParserException e) {
            e.printStackTrace();
        }
    }

    public List<RssData> parse(String rssData) {
        if (parser == null) {
            return new ArrayList<>();
        }

        ArrayList<RssData> rssListItems = new ArrayList<>();
        try {
            parser.setInput(new StringReader(rssData));
            int eventType = parser.getEventType();
            RssData rssListItem = null;
            String text = null;
            while (eventType != XmlPullParser.END_DOCUMENT) {
                if (eventType == XmlPullParser.START_DOCUMENT) {
                    //nothing
                } else if (eventType == XmlPullParser.START_TAG) {
                    final String tagName = parser.getName();
                    switch (tagName) {
                        case "item":
                            rssListItem = new RssData();
                            break;
                    }
                } else if (eventType == XmlPullParser.TEXT) {
                    text = parser.getText();
                } else if (eventType == XmlPullParser.END_TAG) {
                    final String tagName = parser.getName();
                    switch (tagName) {
                        case "item":
                            rssListItems.add(rssListItem);
                            rssListItem = null;
                            break;
                        case "title":
                            if (rssListItem != null) {
                                rssListItem.title = text;
                                text = null;
                            }
                            break;
                        case "description":
                            if (rssListItem != null) {
                                rssListItem.subText = text;
                                text = null;
                            }
                            break;
                        case "link":
                            if (rssListItem != null) {
                                rssListItem.url = text;
                                text = null;
                            }
                            break;
                    }
                }
                eventType = parser.next();
            }
        } catch (XmlPullParserException | IOException e) {
            e.printStackTrace();
        }

        return rssListItems;
    }
}
```
![](images/get_rss_data/11_.png)

#### MainActivityに戻って、RssParserクラスを組み込んで、取得したRSSデータでRecycleViewを更新するようにします。 ####

* RecycleViewを更新するために、RssListAdapterクラスでupdateメソッドを定義しておきます。
```java
    public void updateList(List<RssData> dataset) {
        this.dataset.clear();
        this.dataset.addAll(dataset);
        this.notifyDataSetChanged();
    }
```
![](images/get_rss_data/14_.png)

* MainActivityでrequestRssメソッド内で定義している
onPostExecuteメソッドでログ出力していたコードをRSSデータからRecycleViewを更新する処理に修正します。
```java
            @Override
            protected void onPostExecute(String result) {
                RssParser rssParser = new RssParser();
                List<RssData> rssListItems = rssParser.parse(result);
                rssListAdapter.updateList(rssListItems);
            }
```
![](images/get_rss_data/15_.png)
* 仮想端末で実行すると、RSSで取得したデータがRecycleViewに表示されます。
![](images/get_rss_data/16_.png)