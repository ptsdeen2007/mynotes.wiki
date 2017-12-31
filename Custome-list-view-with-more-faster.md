public class MainActivity extends Activity {
	String [] memeTitles=new String[10];
	String [] memeDiscription=new String[10];
	int [] image={R.drawable.image1,R.drawable.image2,R.drawable.image3,
			R.drawable.image4,R.drawable.image5,R.drawable.image6,R.drawable.image7,
			R.drawable.image8,R.drawable.image9,R.drawable.image10};
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
       
        for (int i = 0; i < 10; i++) {
        	memeTitles[i]="memeTitles"+(i+1);
        	memeDiscription[i]="memeTitles"+(i+1);
        }
       
        ListView lv=(ListView) findViewById(R.id.listView1);
        ptsAdapter pa=new ptsAdapter(this,memeTitles,image,memeDiscription);
        lv.setAdapter(pa);
    }
  }
class myViewHolder{
	ImageView img;
	TextView tvTitle;
	TextView tvDescription;
	
	myViewHolder(View v) 
	{
		img=(ImageView) v.findViewById(R.id.imageView1);
		tvTitle=(TextView) v.findViewById(R.id.textView1);
		tvDescription=(TextView) v.findViewById(R.id.textView2);
	}
}

class ptsAdapter extends ArrayAdapter<String>{
Context context;
int imgs[];
String[] titleArray;
String[] descriptionArray;
	public ptsAdapter(Context context,String[] title,int imgs[],String[] descriptionArray) {
		
		super(context,R.layout.single_row,R.id.textView1,title);
		this.context=context;
		this.imgs=imgs;
		this.titleArray=title;
		this.descriptionArray=descriptionArray;
	}
	@Override
	public View getView(int position, View convertView, ViewGroup parent) {
		View row=convertView;
		myViewHolder holder=null;
		if(row==null)
		{
		LayoutInflater li=(LayoutInflater) context.getSystemService(context.LAYOUT_INFLATER_SERVICE);
		row=li.inflate(R.layout.single_row, parent,false);
		holder=new myViewHolder(row);
		row.setTag(holder);
		}
		else
		{
			holder=(myViewHolder) row.getTag();
		}

		holder.img.setImageResource(imgs[position]);
		holder.tvTitle.setText(titleArray[position]);
		holder.tvDescription.setText(descriptionArray[position]);
		
		return row;
	}}
