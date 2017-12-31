@Override
protected String doInBackground(String[] params) {
    String srtUrl = "http://139.59.21.121/data?action=industry";
    String response="";
    try {
        URL url = new URL(srtUrl);

        HttpURLConnection conn= (HttpURLConnection) url.openConnection();

        //conn.setRequestMethod("POST");
        InputStream in=new BufferedInputStream(conn.getInputStream());
        response = streamToString(in);




    } catch (MalformedURLException e) {
        e.printStackTrace();
    } catch (IOException e) {
        e.printStackTrace();
    }
    return response;
}

String streamToString(InputStream inputStream)  {
    BufferedReader reader=new BufferedReader(new InputStreamReader(inputStream));
    String line="",page="";
    try {
        while ((line=reader.readLine())!=null){
        page+=line;
        }
    } catch (IOException e) {
        e.printStackTrace();
    }finally {
        try {
            inputStream.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
        return page;
    }
}
