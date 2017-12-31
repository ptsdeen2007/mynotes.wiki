import android.content.Context;
import android.support.annotation.LayoutRes;
import android.support.annotation.NonNull;
import android.support.annotation.Nullable;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.ArrayAdapter;
import android.widget.ListView;
import android.widget.TextView;

import java.util.ArrayList;
import java.util.List;

public class MainActivity extends AppCompatActivity {
    String[] ary = {"shamsu", "shahina", "shahrin"};

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ListView lv = (ListView) findViewById(R.id.listview);
        PtsAdapter adapter = new PtsAdapter(this, android.R.layout.simple_list_item_1);
        lv.setAdapter(adapter);
        DataProvider dp = new DataProvider("shamsu", "vk padi");
        adapter.add(dp);
        DataProvider dp1 = new DataProvider("shahina", "veli mukke");
        adapter.add(dp1);

    }
}

class PtsAdapter extends ArrayAdapter {
    List list = new ArrayList();
    Context ctx;

    public PtsAdapter(@NonNull Context context, @LayoutRes int resource) {
        super(context, resource);
        ctx = context;
    }

    @Override
    public void add(@Nullable Object object) {
        super.add(object);
        list.add(object);


    }

    @NonNull
    @Override
    public View getView(int position, @Nullable View row, @NonNull ViewGroup parent) {
        if (row == null) {
            LayoutInflater inflater = (LayoutInflater) ctx.getSystemService(ctx.LAYOUT_INFLATER_SERVICE);
            row = inflater.inflate(R.layout.single_row, parent, false);

        }
        ((TextView) row.findViewById(R.id.tvnaem)).setText(((DataProvider) list.get(position)).getName());
        ((TextView) row.findViewById(R.id.tvplace)).setText(((DataProvider) list.get(position)).getPlace());


        return row;
    }
}


class DataProvider {
    String name, place;

    public DataProvider(String name, String place) {
        this.name = name;
        this.place = place;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getPlace() {
        return place;
    }

    public void setPlace(String place) {
        this.place = place;
    }
}

