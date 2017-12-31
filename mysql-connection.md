Init.php
<?php 
$db_name="id428778_library";
$mysql_user="root";
$mysql_pass="";
$server_name="localhost";
$con=mysqli_connect($server_name,$mysql_user,$mysql_pass,$db_name);
if(!$con)
{
	//echo "connection err";

} 
else{
//echo "data base connected";
}
?>
Register.php
<?php 
require "init.php";
$name=$_POST["name"];
$user_place=$_POST["place"];

$sql_query="insert into testtable values('$name','$user_place');";
if(mysqli_query($con,$sql_query))
{
	echo "inserted 1";
	
}
else
{
	echo " insertion err";
}
?>
On main activity

   public void call(View v) {

name=etname.getText().toString();
place=etplace.getText().toString();
String method="register";
Backgroundtask backgroundtask=new Backgroundtask(this);//pass the context .6
backgroundtask.execute(method,name,place);
}

public class Backgroundtask extends AsyncTask<String, Void, String>{//type this
	Context ctx;
	String myresult="noresult";
	Backgroundtask(Context ctx) {//..5
		this.ctx=ctx;
	}
	
	@Override
	protected void onPreExecute() {//select this method.2
		// TODO Auto-generated method stub
		super.onPreExecute();
	}

	@Override
	protected String doInBackground(String... params) {//this will aouto inplimenting.1
		// params array here .7
		String method=params[0];
		String name,place;
		name=params[1];
		place=params[2];
		// to pass the data to web page
		String stringUrl="http://10.0.2.2/webapp/register.php";
		
		try {

			URL url=new URL(stringUrl);
			
			HttpURLConnection httpURLConnection=(HttpURLConnection) url.openConnection();
		
			httpURLConnection.setRequestMethod("POST");//to use post mentode or get
			//httpURLConnection.setDoInput(true);//no need
			httpURLConnection.setDoOutput(true);

			  //OutputStream OS=httpURLConnection.getOutputStream();
			OutputStream OS=httpURLConnection.getOutputStream();
		
;
			BufferedWriter bufferedWriter=new BufferedWriter(new OutputStreamWriter(OS,"UTF-8"));

			//encode data before senting 
			String data=URLEncoder.encode("name","UTF-8")+"="+URLEncoder.encode(name,"UTF-8")+"&"+
					URLEncoder.encode("place","UTF-8")+"="+URLEncoder.encode(place,"UTF-8");
			
			//String data ="name="+name+"&"+"place="+place;//this will also work first "name" is post wariable of php
			
			//sending
			bufferedWriter.write(data);
			bufferedWriter.flush();
			bufferedWriter.close();
			OS.close();

			//to get response from the server
			/*InputStream IS=httpURLConnection.getInputStream();
			IS.close();
			myresult="success";*/
			
			InputStream inputStream =httpURLConnection.getInputStream();
			BufferedReader bufferedReader=new BufferedReader(new InputStreamReader(inputStream, "iso-8859-1"));
			String response="";
			String line="";
			while ((line=bufferedReader.readLine())!=null)
			{
				response+=line;
			}
			bufferedReader.close();
			inputStream.close();
			httpURLConnection.disconnect();
			myresult=response;
			return response;
			
			//return myresult;
			
			
		} catch (MalformedURLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
				
			
		return null;
	}

	@Override
		protected void onProgressUpdate(Void... values) {//select this method.3
			// TODO Auto-generated method stub
			super.onProgressUpdate(values);
			Toast.makeText(ctx,"progress", Toast.LENGTH_LONG).show();
		}
	
	@Override
		protected void onPostExecute(String result) {//select this method.4
			// result is the retun value of doInBackground
			Toast.makeText(ctx, myresult, Toast.LENGTH_LONG).show();
		}

}

