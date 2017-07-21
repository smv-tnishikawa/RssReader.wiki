* Web上にあるRSSデータを取得する処理を作成していきます。
* AndroidではWeb上のデータを取得するような時間のかかる処理は、画面の表示処理などを行っているUIスレッドとは別のスレッドで実行する必要があります。
* そこで、AsyncWebAccessクラスを作成し、AsyncTaskを継承して別スレッドでWeb上からデータ取得を行います。
![](images/get_rss_data/1_.png)
* AsyncWebAccessクラスを作成します。
![](images/get_rss_data/2_.png)
* AsyncWebAccessクラスにAsyncTaskを継承させ、必要なメソッドをオーバーライドします。一旦、中身は空のままにしておきます。
![](images/get_rss_data/3_.png)

* Androidではアプリからインターネットにアクセスするには、インターネットアクセスのPermissionが必要になります。
* app/manifestsのAndroidManifest.xmlを開き、下記のインターネットアクセスのPermissionを追加します。
<pre>

 '/<uses-permission android:name="android.permission.INTERNET" />'

</pre>
![](images/get_rss_data/4_.png)



![](images/get_rss_data/5_.png)
![](images/get_rss_data/6_.png)
![](images/get_rss_data/7_.png)
![](images/get_rss_data/8_.png)
![](images/get_rss_data/9_.png)
![](images/get_rss_data/10_.png)
![](images/get_rss_data/11_.png)
![](images/get_rss_data/12_.png)
![](images/get_rss_data/13_.png)
![](images/get_rss_data/14_.png)
![](images/get_rss_data/15_.png)
![](images/get_rss_data/16_.png)