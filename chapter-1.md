Thread
-------

final android.os.Handler handler1 = new android.os.Handler();
Runnable CheckConnectivity1 = new Runnable() {
    @Override
    public void run() {

        handler1.postDelayed(this, 600);

}
};
handler1.post(CheckConnectivity1);

work after dilay
-----------------

final int SPLASH_TIME_OUT = 1000;
new android.os. Handler().postDelayed(new Runnable() {//Os
    @Override
    public void run() {
        loadMap();
    }
}, SPLASH_TIME_OUT);

double tap to exit
-------------------
if (doubleBackToExitPressedOnce){
    super.onBackPressed();
    doubleBackToExitPressedOnce=false;
    return;
}
this.doubleBackToExitPressedOnce = true;
new android.os.Handler().postDelayed(new Runnable() {
    @Override
    public void run() {
        if (doubleBackToExitPressedOnce){
            Toast.makeText(getApplicationContext(), "Please click BACK again to exit", Toast.LENGTH_SHORT).show();
        }
        doubleBackToExitPressedOnce=false;
    }
}, 2000);

brightness control
------------------

<uses-permission android:name="android.permission.WRITE_SETTINGS"/>
public void setScreenBrightness(int brightnessValue) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M ){
        if( Settings.System.canWrite(this)) {
            Settings.System.putInt(this.getContentResolver(), Settings.System.SCREEN_BRIGHTNESS, brightnessValue);
        }else {
            Intent intent = new Intent(android.provider.Settings.ACTION_MANAGE_WRITE_SETTINGS);
            intent.setData(Uri.parse("package:" + this.getPackageName()));
            intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
            startActivity(intent);
        }
        return;
    }
    Settings.System.putInt(this.getContentResolver(), Settings.System.SCREEN_BRIGHTNESS, brightnessValue);
}

britness level
---------------
int Brightness = Settings.System.getInt(getContentResolver(),Settings.System.SCREEN_BRIGHTNESS,0);

Enume example

enum MyEnume {NO,DOSUMTHING}
MyEnume action=MyEnume.NO;

Dispaly Propretties
--------------------
DisplayMetrics displayMetrics = new DisplayMetrics();
getWindowManager().getDefaultDisplay().getMetrics(displayMetrics);
int height = displayMetrics.heightPixels;
final int width = displayMetrics.widthPixels;

GetCurent oriantation
----------------------
getResources().getConfiguration().orientation==Configuration.ORIENTATION_PORTRAIT

SetOriantation
----------------
setRequestedOrientation (ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE);

selector at drawable

<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
<item android:state_checked="true"
    android:drawable="@drawable/ic_screan_filter_on"/>
    <item android:state_checked="false"
        android:drawable="@drawable/ic_screan_filter_off"/>

</selector>

enumarator
----------
enum Direction {UP, LEFT, RIGHT, DOWN }
MyEnume action = MyEnume.NO;
int position = Direction.valueOf(direction).ordinal();
Direction.values()[1].toString()
Direction direction = Direction.valueOf("RIGHT");

ratting application

private void showRater() {
    Uri uri = Uri.parse("market://details?id=" + getApplicationContext().getPackageName());
    Intent goToMarket = new Intent(Intent.ACTION_VIEW, uri);
    // To count with Play market backstack, After pressing back button,
    // to taken back to our application, we need to add following flags to intent.
    goToMarket.addFlags(Intent.FLAG_ACTIVITY_NO_HISTORY |
            Intent.FLAG_ACTIVITY_NEW_DOCUMENT |
            Intent.FLAG_ACTIVITY_MULTIPLE_TASK);
    try {
        startActivity(goToMarket);
    } catch (ActivityNotFoundException e) {
        startActivity(new Intent(Intent.ACTION_VIEW,
                Uri.parse("http://play.google.com/store/apps/details?id=" + getApplicationContext().getPackageName())));
    }
}