**# example of a table**

```
[TableName("cuentas")] //we can change the name of the table (optional)
    public class Cuenta : TableBase
    {
       [TableName("cuenta")] //opcional
    public class Cuenta : TableBase
    {
        [PrimaryKey]
        public int id { set; get; }
        public DateTime date_created { set; get; }
        public DateTime date_updated { set; get; }
        public int rol_id { set; get; }
        public string account { set; get; }
        public string password { set; get; }

        [FieldOmite]
        public string name { set; get; }

        [FieldOmite]
        public string rolname { set; get; }
        [FieldOmite]
        public int count { set; get; }
        
        
        //CUSTOM METHODS FOR THIS TABLE
        
        public static Cuenta Get(int id)
        {
            string table = Table.Name<Cuenta>();
            return MYSQL.Query<Cuenta>($"SELECT * FROM `{table}` WHERE id='{id}'").FirstOrDefault();
        }

        public static Cuenta Get(string account, string password)
        {
            string table = Table.Name<Cuenta>();
            return MYSQL.Query<Cuenta>($"SELECT * FROM `{table}` WHERE account='{account.ToLower()}' AND password='{password.MySQLEscape()}'").FirstOrDefault();
        }

        public static List<Cuenta> List()
        {
            string table = Table.Name<Cuenta>();
            return MYSQL.Query<Cuenta>($"SELECT * FROM `{table}`");
        }
    }
    
```