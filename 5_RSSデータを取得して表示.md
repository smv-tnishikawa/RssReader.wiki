* Web上にあるRSSデータを取得する処理を作成していきます。
* AndroidではWeb上のデータを取得するような時間のかかる処理は、画面の表示処理などを行っているUIスレッドとは別のスレッドで実行する必要があります。
* そこで、AsyncWebAccessクラスを作成し、AsyncTaskを継承して別スレッドでWeb上からデータ取得を行います。

* AsyncWebAccessクラスを作成します。
![](images/get_rss_data/1_.png)
![](images/get_rss_data/2_.png)
* AsyncWebAccessクラスにAsyncTaskを継承させ、必要なメソッドをオーバーライドします。一旦、中身は空のままにしておきます。
![](images/get_rss_data/3_.png)

* Androidではアプリからインターネットにアクセスするには、インターネットアクセスのPermissionが必要になります。
* app/manifestsのAndroidManifest.xmlを開き、インターネットアクセスのPermissionを追加しておきます。
<pre>
&lt;uses-permission android:name="android.permission.INTERNET" /&gt;
</pre>
![](images/get_rss_data/4_.png)

* AsyncWebAccessクラスに戻り、別スレッドで行う処理をdoInBackgroundに実装します。
* 例外処理でゴチャゴチャしてますが、URLを受け取り、そのURLからデータを取得して、データをStringにして返す単純な処理です。
<pre>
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
</pre>
* 別スレッドでの処理終了後に呼ばれるonPostExecuteメソッド内では、取得したRSSからListViewを更新する処理を後で実装します。
* この処理はMainActivity側にまとめておきたいので、AsyncWebAccessクラスを抽象クラスに変更し、
onPostExecuteメソッドは抽象メソッドとして宣言しておきます。
<pre>
public abstract class AsyncWebAccess extends AsyncTask<String, Void, String> {
    ...
    @Override
    protected abstract void onPostExecute(String result);
}
</pre>
![](images/get_rss_data/5_.png)

* MainActivityに戻って、Rssデータを取得してListViewを更新するrequestRssメソッドをAsyncWebAccessを使って実装します。
* ここではまだ、取得したRSSデータはデバッグログに出力して、RSSデータがちゃんと取得できているか確認できるようにしておきます。
<pre>
    private void requestRss() {
        final AsyncWebAccess asyncWebAccess = new AsyncWebAccess() {
            @Override
            protected void onPostExecute(String result) {
                Log.d(TAG,result);
            }
        };
        String[] params = {"http://feeds.feedburner.com/hatena/b/hotentry"};
        asyncWebAccess.execute(params);
    }
</pre>
![](images/get_rss_data/6_.png)
* onCreateでrequestRssメソッドを呼び出すようにしておきます。
![](images/get_rss_data/7_.png)
* デバッグログを表示する際にどのクラスのログなのかわかりやすくするためにTAGを宣言しておきます。
<pre>
    private static final String TAG = MainActivity.class.getSimpleName();
</pre>
![](images/get_rss_data/8_.png)

![](images/get_rss_data/9_.png)
![](images/get_rss_data/10_.png)
![](images/get_rss_data/11_.png)
![](images/get_rss_data/12_.png)
![](images/get_rss_data/13_.png)
![](images/get_rss_data/14_.png)
![](images/get_rss_data/15_.png)
![](images/get_rss_data/16_.png)