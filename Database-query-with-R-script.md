Read data from the database

```r
# install.packages("RPostgreSQL")
require("RPostgreSQL")

# load the PostgreSQL driver
drv=dbDriver("PostgreSQL")

# create a connection to the postgres database
con <- dbConnect(drv, dbname = "epimed_prod",
                 host = "epimed-db.imag.fr", port = 5432,
                 user = "*", password = "*")

# load data
query = "select * from view_exp_group where main_gse_number='GSE10846'";
data = dbGetQuery(con, query)

# close the connection
dbDisconnect(con)
dbUnloadDriver(drv)
```