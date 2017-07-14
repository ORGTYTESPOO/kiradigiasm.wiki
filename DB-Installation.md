# Install PostgreSQL and PostGIS
* PostgreSQL 9.5 
* PostGIS 2.2.2
# Create database 
    CREATE DATABASE "asm-xx-xx"
      WITH OWNER = xxxxxxx
        ENCODING = 'UTF8'
        TABLESPACE = pg_default
        LC_COLLATE = 'fi_FI.UTF-8'
        LC_CTYPE = 'fi_FI.UTF-8'
        CONNECTION LIMIT = -1;
# Create extension postgis for your just created database "asm-xx-xx"
`CREATE EXTENSION postgis;`
# Load SQL
* Replace [youradmin] with your admin role (i.e postgres)
* Run [asm.sql](https://github.com/ORGTYTESPOO/kiradigiasm/blob/master/asm.sql)
# UML (click image)
[![](https://raw.githubusercontent.com/ORGTYTESPOO/kiradigiasm/master/asm.png)](https://raw.githubusercontent.com/ORGTYTESPOO/kiradigiasm/master/asm.png)