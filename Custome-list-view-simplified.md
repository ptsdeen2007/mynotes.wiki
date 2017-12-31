public class MainActivity extends AppCompatActivity {
ListView lv;

    String[] name={"name1","name2"};

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        lv=(ListView) findViewById(R.id.listView);
        lv.setAdapter(new CustomAdapter(this,name));
    }
}

class CustomAdapter extends ArrayAdapter{
    Context ctx;
    public CustomAdapter( Context context,String[] name) {
        super(context, R.layout.single_row,R.id.textView,name);
        ctx=context;
    }

    @NonNull
    @Override
    public View getView(int position, @Nullable View row, @NonNull ViewGroup parent) {
      if (row==null) {
           Log.d("gtec", "hello"+position);
            LayoutInflater li = (LayoutInflater) ctx.getSystemService(ctx.LAYOUT_INFLATER_SERVICE);
            row = li.inflate(R.layout.single_row, parent, false);
      }
        ((TextView)row.findViewById(R.id.textView)).setText("shamsu "+position);
        return  row;
    }
}
