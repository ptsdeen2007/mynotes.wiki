protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_splash_screan);

    final int SPLASH_TIME_OUT = 3000;
    new Handler().postDelayed(new Runnable() {//Os
        @Override
        public void run() {

            Intent i = new Intent(SplashScrean.this, MainActivity.class);
            startActivity(i);
            finish();
        }
    }, SPLASH_TIME_OUT);
}
