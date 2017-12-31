
sqlite operations

<code>
public class DataBaseHelper extends SQLiteOpenHelper {
    Context context;
    public DataBaseHelper(Context context) {
        super(context, DBvalue.DB_NAME, null, DBvalue.VERSION_NUMBER);
        Log.d(DBvalue.TAG, "DataBaseHelper: ");
        this.context = context;
    }
    @Override
    public void onCreate(SQLiteDatabase db) {
        String create = "CREATE TABLE " + DBvalue.TABLE_NAME + "(" + DBvalue.COLUMN_REGNO + " varchar(50)," + DBvalue.COLUMN_NAME + " varchar(50)," + DBvalue.COLUMN_PLSCE + " varchar(50));";
        try {
            db.execSQL(create);
            Toast.makeText(context, "Table was created", Toast.LENGTH_SHORT).show();
            Log.d("gtec", "table was created");
        } catch (SQLException e) {
            e.printStackTrace();
            Log.d("gtec", "table not created");
        }
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        try {
            db.execSQL("drop table if exists " + DBvalue.TABLE_NAME + ";");
            onCreate(db);
        } catch (SQLException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
    }

    void dataBaseInsert(String... myvalues) {
        SQLiteDatabase db = this.getWritableDatabase();
        ContentValues cv = new ContentValues();
        cv.put(DBvalue.COLUMN_REGNO, myvalues[0]);
        cv.put(DBvalue.COLUMN_NAME, myvalues[1]);
        cv.put(DBvalue.COLUMN_PLSCE, myvalues[2]);
        long count = db.insert(DBvalue.TABLE_NAME, null, cv);
    }

    Cursor getData(SQLiteDatabase db) {
        Cursor cursor = db.query(DBvalue.TABLE_NAME, null, null, null, null, null, null);
        return cursor;
    }

    Cursor getContact(SQLiteDatabase db, String s) {
        String[] projection = {DBvalue.COLUMN_NAME, DBvalue.COLUMN_PLSCE};
        String selection = DBvalue.COLUMN_REGNO + " like  ?";
        String[] selectionarg = {s};
        Cursor cursor = db.query(DBvalue.TABLE_NAME, projection, selection, selectionarg, null, null, null);
        return cursor;
    }

    void deleteContact(SQLiteDatabase db, String s) {
        String selection = DBvalue.COLUMN_REGNO + " like  ?";
        String[] selectionarg = {s};
        int a = db.delete(DBvalue.TABLE_NAME, selection, selectionarg);
        Toast.makeText(context, a + " contact deleted", Toast.LENGTH_SHORT).show();
    }

    void updateContact(SQLiteDatabase db, ContentValues cv, String s) {
        String selection = DBvalue.COLUMN_REGNO + " like  ?";
        String[] selectionarg = {s};
        int count = db.update(DBvalue.TABLE_NAME, cv, selection, selectionarg);
        Toast.makeText(context, count + " Recod updated", Toast.LENGTH_SHORT).show();
    }
}
`<\code>








