**# MYSQL Methods**

**start connection to mysql**
```
    MYSQL.Init("127.0.0.1", 3306, "root", "", "demo_core"); //host, port, user, password, database_name
```

**connection status with mysql**
```
 bool mysql_status = MYSQL.CheckStatus();
```

**if the database exists**
```
 bool isCreate = MYSQL.CreateDataBase();
```


**if the database exists we can create tables**
```
if (isCreate)
            {
                //Creamos las tablas
                MYSQL.CreateTable<Cuenta>();

                //Si no hay tablas la creamos
                if (MYSQL.Table<Cuenta>().Count == 0)
                {
                    Cuenta cuenta = new Cuenta();
                    cuenta.date_created = DateTime.Now;
                    cuenta.date_updated = DateTime.Now;
                    cuenta.account = "admin";
                    cuenta.password = "admin";
                    cuenta.name = "avalontm";

                    if (cuenta.Insert())
                    {
                        LOG.WriteLine($"[Table] the 'account' table has been created.");
                    }
                }
            }
```

**QUERY**
```
   return MYSQL.Query<Cuenta>($"SELECT * FROM `{table}` WHERE id='{id}'").FirstOrDefault(); //return List
```

**ExecuteScalar**
```
 return int.Parse( MYSQL.ExecuteScalar($"SELECT COUNT(*) FROM `cuentas`")); //return int
```

**DB**
```
DB dbCuenta = new DB();

            List<Cuenta> cuentas = dbCuenta.Table("cuenta AS c")
                .Join("roles AS r", "r.rol_id", "=", "c.rol_id")
                .Join("users AS u", "u.account_id", "=", "c.id")
                .Select("c.*, r.name AS rolname, u.name AS name, COUNT(c.id) AS count")
                .Where("c.rol_id", ">", "0")
                .OrderBy("name", OrderBY.DESC)
                .GroupBy("c.rol_id")
                .Get<Cuenta>();

            Console.WriteLine($"\n[QUERY] ({dbCuenta.ToString()})\n");

            Console.WriteLine($"\n[RESULTS]\n");
            foreach (var cuenta in cuentas)
            {
                Console.WriteLine($"[Cuenta] ID: {cuenta.id} | NAME: {cuenta.name} | ROL: {cuenta.rolname} | COUNT: {cuenta.count}");
            }
```