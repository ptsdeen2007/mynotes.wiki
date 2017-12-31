package com.example.shamsu.sentjsontoserver;


import java.io.BufferedOutputStream;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.OutputStream;
import java.net.HttpURLConnection;
import java.net.MalformedURLException;
import java.net.ProtocolException;
import java.net.URL;

import android.content.Context;
import android.os.AsyncTask;
import android.os.Bundle;
import android.support.annotation.Nullable;
import android.util.Log;
import android.view.View;
import android.widget.Toast;
import android.app.Activity;

import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;


public class MainActivity extends Activity {
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

    }

    public void call(View v) {
        BackgrounTask bt = new BackgrounTask(this);
        bt.execute("");
    }
}


class BackgrounTask extends AsyncTask<String, Void, String> {
    Context ctx;

    public BackgrounTask(Context ctx) {
        this.ctx = ctx;
    }

    @Override
    protected String doInBackground(String... params) {
        InputStream is;
        String contentAsString = "no data";

        //constants
        URL url = null;
        try {
            url = new URL("http://yourUrl");
            //Create JOBJ
            JSONObject jobToSent = new JSONObject();
            jobToSent.put("username", "naerema2@cybaze.com");
            jobToSent.put("psw", "neimo");

            String message = jobToSent.toString();
            Log.d("gtec", message);

            HttpURLConnection conn = (HttpURLConnection) url.openConnection();

            conn.setReadTimeout(10000 /*milliseconds*/);
            conn.setConnectTimeout(15000 /* milliseconds */);
            conn.setRequestMethod("POST");
            conn.setDoInput(true);
            conn.setDoOutput(true);
            conn.setFixedLengthStreamingMode(message.getBytes().length);
            
            //make some HTTP header nicety
            conn.setRequestProperty("Content-Type", "application/json;charset=utf-8");
            conn.setRequestProperty("X-Requested-With", "XMLHttpRequest");

            //open
            conn.connect();

            //setup send
            OutputStream os = new BufferedOutputStream(conn.getOutputStream());
            os.write(message.getBytes());
            //clean up
            os.flush();

            //do somehting with response
            is = conn.getInputStream();
            contentAsString = streamToString(is);
        } catch (MalformedURLException e) {
            e.printStackTrace();
        } catch (ProtocolException e) {
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        } catch (JSONException e) {
            e.printStackTrace();
        }


        return contentAsString;

    }



    @Override
    protected void onPostExecute(String s) {
        super.onPostExecute(s);
        try {

            JSONArray jsonArray = new JSONArray(s);
            JSONObject jsonObject = jsonArray.getJSONObject(0);
            String status = jsonObject.getString("status");
            String name = jsonObject.getString("name");
            String message = jsonObject.getString("message");

            Log.d("gtec", "status = " + status);
            Log.d("gtec", "name = " + name);
            Log.d("gtec", "message = " + message);
        } catch (JSONException e) {
            e.printStackTrace();
        }

        Toast.makeText(ctx, s, Toast.LENGTH_LONG).show();
    }


    String streamToString(InputStream inputStream) {
        BufferedReader reader = new BufferedReader(new InputStreamReader(inputStream));
        String line = "", page = "";
        try {
            while ((line = reader.readLine()) != null) {
                page += line;
            }
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            try {
                inputStream.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
            return page;
        }
    }

}

