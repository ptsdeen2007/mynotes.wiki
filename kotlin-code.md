ListView lv = (ListView) findViewById(R.id.lv);
ArrayAdapter adapter = new ArrayAdapter<String>(this, android.R.layout.simple_list_item_1, new String[]{"hello", "hi"});
lv.setAdapter( adapter);
lv.setOnItemClickListener(new AdapterView.OnItemClickListener() {
    @Override
    public void onItemClick(AdapterView<?> adapterView, View view, int i, long l) {
        Toast.makeText(MainActivity.this, "clicked", Toast.LENGTH_SHORT).show();
    }
});

val lv = findViewById(R.id.lv) as ListView
val adapter = ArrayAdapter(this, android.R.layout.simple_list_item_1, arrayOf("hello", "hi"))
lv.adapter = adapter
lv.onItemClickListener = AdapterView.OnItemClickListener { adapterView, view, i, l ->
Toast.makeText(this@MainActivity, "clicked", Toast.LENGTH_SHORT).show() }

shareThisApp.onClick {
    share("Hey! I'm loving to use "+resources.getString(R.string.app_name)+
" . Download it here -  https://play.google.com/store/apps/details?id="+packageName,"Share")
}

List using ArrayAdapter

class RequistActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_requist)

        val adapter=RequistAdapter(this,android.R.layout.simple_list_item_1)
        lv_requist.adapter=adapter
        val data=RequistModel("vkp group","mk","1234")
        val data2=RequistModel("mlp group","mk2","123")
        adapter.add(data)
        adapter.add(data2)
    }
}
class RequistAdapter(ctx:Context,resource: Int):ArrayAdapter<RequistModel>(ctx,resource){
    val list= mutableListOf<RequistModel>()
    var ctx : Context
    var resource:Int

    init {
        this.ctx=ctx
        this.resource=resource
    }

    override fun add(obj: RequistModel) {
        super.add(obj)
        list.add(obj)
    }

    override fun getView(position: Int, convertView: View?, parent: ViewGroup?): View {
       val inflater= ctx.getSystemService(Context.LAYOUT_INFLATER_SERVICE) as LayoutInflater
        val view=inflater.inflate(R.layout.single_row_requist,null)
        val tv1=view.findViewById<TextView>(R.id.textView)
        val tv2=view.findViewById<TextView>(R.id.textView2)
        tv1.text=list[position].groupname
        tv2.text=list[position].senterId
        return view
    }
}
class RequistModel{
    val groupname:String
    val senterId:String
    val groupKey:String
    constructor(groupname: String, senterId: String, groupKey: String) {
        this.groupname = groupname
        this.senterId = senterId
        this.groupKey = groupKey
    }
}

read asset file
val json = context.assets.fileAsString("json", "config.json")

fun AssetManager.fileAsString(subdirectory: String, filename: String): String {
  return open("$filename").use {
  it.readBytes().toString(Charset.defaultCharset())
  }
}

val data= assets.open("timezone.json").use { it.readBytes().toString(Charset.defaultCharset()) }

Read Write data to file
val path = getFilesDir()

val letDirectory = File(path, "LET")
letDirectory.mkdirs()

val file = File(letDirectory, "Records.txt")

writing

file.writeText("hi")

or
file.appendText("hello")

reading
file.readText()