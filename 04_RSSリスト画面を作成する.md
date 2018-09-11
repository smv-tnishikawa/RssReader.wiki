#### RSSリスト画面を作成 ####
* RSSのリストを表示する部分をRecycleViewという部品を使って作成していきます。

#### RecycleViewを使えるようにする ####
* GradleScript->bundle.gradle(Module:app)を開きます。
* dependenciesの中にライブラリを追加するコード書いて、RecycleViewを使えるようにします。
下記のように書かれた行があるはずなので
```
implementation 'com.android.support:appcompat-v7:28.0.0-rc01'
```
ここの27.1.1という部分のバージョンに合わせてrecyclerviewにも指定して下記のように追加します。
```
implementation 'com.android.support:recyclerview-v7:28.0.0-rc01'
```
![](images/rss_list_activity/45_.png)

#### RecycleViewを画面に配置 ####
* app->res->layout->activity_main.xml を開きます。
* layout編集の下の方にある、DesignタブからTextタブに切り替えます。
* 画面のlayoutファイルにもともと置かれているTextViewの代わりにリスト表示をしてくれるRecycleViewを追加します。
```xml
<FrameLayout
        android:id="@+id/content"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintBottom_toTopOf="@id/navigation"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent">

        <android.support.v7.widget.RecyclerView
            android:id="@+id/rss_list_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:scrollbars="vertical" />
    </FrameLayout>
```
![](images/rss_list_activity/34_.png)

#### RecycleViewに表示される項目の管理に必要なRssListAdapterクラスを追加します。 ####
* app/javaの中でMainActivityの入っているディレクトリを選択して右クリックします。
* New -> Java Class と選択します。
![](images/rss_list_activity/5_.png)
* NameにRssListAdapterと入力してOKでクラスを作成します。
![](images/rss_list_activity/33_.png)
![](images/rss_list_activity/6_.png)
* 同じようにしてRssDataクラスも作成しておきます。
![](images/rss_list_activity/38_.png)
* RssListAdapterにRecyclerView.Adapterを継承させます。
```
public class RssListAdapter extends RecyclerView.Adapter<RssListAdapter.ViewHolder> {
}
```

![](images/rss_list_activity/35_.png)
* RecyclerView.Adapterを継承させるとエラーが出るので、クリックしてimplement methodsを選択して実装を追加していきます。
![](images/rss_list_activity/36_.png)
![](images/rss_list_activity/37_.png)
* impotが足りないので、エラーになると思うので適時解決してください。
* RssListAdapter.ViewHolderはまだ実装していないので、仮の実装をインナークラスとして追加しておきます。
```java
public class RssListAdapter extends RecyclerView.Adapter<RssListAdapter.ViewHolder> {

    @Override
    public RssListAdapter.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        return null;
    }

    @Override
    public void onBindViewHolder(RssListAdapter.ViewHolder holder, int position) {

    }

    @Override
    public int getItemCount() {
        return 0;
    }

    static class ViewHolder extends RecyclerView.ViewHolder{

        public ViewHolder(View itemView) {
            super(itemView);
        }
    }
}
```
#### importを自動で解決する設定 ####
* import の設定が手動だと面倒なので、以下の設定を入れておくと良いでしょう。
この設定を入れておくとリアルタイムでimportを自動で解決してくれます。
```
Optimize imports on the fly
Add unambiguous on the fly
```
![](images/rss_list_activity/auto_import.png)

#### RecycleViewの１項目分のlayoutファイルを作成します。 ####
* app/res/layoutで右クリックして、New -> Layout resource fileで追加します。
![](images/rss_list_activity/12_.png)
* File nameにrss_list_itemと入力してOKで作成します。
![](images/rss_list_activity/13_.png)
* 作成したlayoutファイルが表示されます。
![](images/rss_list_activity/14_.png)
* 下記のようにTextViewを2つ配置します。
```xml
<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginBottom="10dp"
    android:layout_marginTop="10dp"
    android:background="?android:selectableItemBackground"
    android:clickable="true"
    android:focusable="true"
    android:foreground="?android:attr/selectableItemBackground">

    <TextView
        android:id="@+id/titleText"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginEnd="10dp"
        android:layout_marginStart="10dp"
        android:text="TextView"
        android:textAppearance="@style/TextAppearance.AppCompat.Body1"
        app:layout_constraintBottom_toTopOf="@id/subText"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/subText"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginEnd="10dp"
        android:layout_marginStart="10dp"
        android:text="TextView"
        android:textAppearance="@style/TextAppearance.AppCompat.Caption"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />
    />

</android.support.constraint.ConstraintLayout>
```
#### RssDataにRSSのタイトルと内容、URL格納数フィールドを追加します。 ####
```java
public class RssData {

    public String title;
    public String subText;
    public String url;
}
```
![](images/rss_list_activity/41_.png)

#### ListViewの項目を表示する処理を追加します。 ####
* app/java のMainActivityに行って、initListViewメソッドを追加します。
```java
    private void initListView() {
        final RecyclerView rssListView = (RecyclerView) findViewById(R.id.rss_list_view);
        rssListView.setHasFixedSize(true);
        rssListView.setLayoutManager(new LinearLayoutManager(this));

        final ArrayList rssListItems = new ArrayList<>();
        for (int i = 0; i < 3; i++) {
            RssData item = new RssData();
            item.title = "テストタイトル";
            item.subText = "テストテキスト";
            rssListItems.add(item);
        }

        RssListAdapter rssListAdapter = new RssListAdapter(rssListItems);
        rssListView.setAdapter(rssListAdapter);
    }
```
下記の行でエラーが出ますが、次のRssListAdapterの実装が終われば消えるのでとりあえずは無視しておきます。
```java
RssListAdapter rssListAdapter = new RssListAdapter(rssListItems);
```

![](images/rss_list_activity/39_.png)
* onCreateメソッドでinitListViewメソッドを呼び出すよう修正します。
![](images/rss_list_activity/40_.png)



#### RssListAdapterでRssDataを扱う処理を追加します。 ####
* RecyclerViewで項目ごとに処理する内容をonBindViewHolderなどをオーバーライドして記述します。
```java
public class RssListAdapter extends RecyclerView.Adapter<RssListAdapter.ViewHolder> {

    private List<RssData> dataset;
    private OnItemClickListener onItemClickListener;

    public RssListAdapter(List<RssData> dataset) {
        this.dataset = dataset;
    }

    @Override
    public ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View v = LayoutInflater.from(parent.getContext())
                .inflate(R.layout.rss_list_item, parent, false);
        return new ViewHolder(v);
    }

    @Override
    public void onBindViewHolder(final ViewHolder holder, final int position) {
        holder.titleTextView.setText(dataset.get(position).title);
        holder.subTextView.setText(dataset.get(position).title);

        if (onItemClickListener != null) {
            holder.itemView.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    onItemClickListener.onClick(view, dataset.get(holder.getAdapterPosition()));
                }
            });
        }
    }

    @Override
    public int getItemCount() {
        return dataset.size();
    }

    public void setOnClickListener(RssListAdapter.OnItemClickListener onClickListener) {
        this.onItemClickListener = onClickListener;
    }

    static class ViewHolder extends RecyclerView.ViewHolder {
        View itemView;
        TextView titleTextView;
        TextView subTextView;

        public ViewHolder(View itemView) {
            super(itemView);
            this.itemView = itemView;
            this.titleTextView = (TextView) itemView.findViewById(R.id.titleText);
            this.subTextView = (TextView) itemView.findViewById(R.id.subText);
        }
    }

    public interface OnItemClickListener {
        void onClick(View view, RssData rssData);
    }
}
```

#### MainActivityの不要な処理を削除します。 ####
* MainActivityに戻って、RecyclerViewを置く際に消したTextViewの処理を消しておきます。
![](images/rss_list_activity/19_.png)
* フィールドに保持していた変数も使わないので消していきます。
![](images/rss_list_activity/20_.png)
* 消した変数も使わないので消していきます。
![](images/rss_list_activity/21_.png)
![](images/rss_list_activity/22_.png)
![](images/rss_list_activity/23_.png)
![](images/rss_list_activity/24_.png)
```
public class MainActivity extends AppCompatActivity {

    private BottomNavigationView.OnNavigationItemSelectedListener mOnNavigationItemSelectedListener
            = new BottomNavigationView.OnNavigationItemSelectedListener() {

        @Override
        public boolean onNavigationItemSelected(@NonNull MenuItem item) {
            switch (item.getItemId()) {
                case R.id.navigation_home:
                    return true;
                case R.id.navigation_dashboard:
                    return true;
                case R.id.navigation_notifications:
                    return true;
            }
            return false;
        }
    };

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        BottomNavigationView navigation = (BottomNavigationView) findViewById(R.id.navigation);
        navigation.setOnNavigationItemSelectedListener(mOnNavigationItemSelectedListener);

        initListView();
    }


    private void initListView() {
        final RecyclerView rssListView = (RecyclerView) findViewById(R.id.rss_list_view);
        rssListView.setHasFixedSize(true);
        rssListView.setLayoutManager(new LinearLayoutManager(this));

        final ArrayList rssListItems = new ArrayList<>();
        for (int i = 0; i < 3; i++) {
            RssData item = new RssData();
            item.title = "テストタイトル";
            item.subText = "テストテキスト";
            rssListItems.add(item);
        }

        RssListAdapter rssListAdapter = new RssListAdapter(rssListItems);
        rssListView.setAdapter(rssListAdapter);
    }
}
```

* ここまでで、エラーもなくなり仮想端末で実行できる状態になっているはずなので実行してみると、このような画面になります。
![](images/rss_list_activity/44_.png)