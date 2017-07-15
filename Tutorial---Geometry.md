# **Points**   

# Some ERRORS that might come up   

`ERROR: Geometry type (Point) does not match column type (MultiPoint)`   
Trying to insert geometry from table a to table b when table a has POINT and table b has MULTIPOINT   

`ERROR: Column has Z dimension but geometry does not`   
Using ST_Multi works only for 2D geometry:   

To be sure you might want to dissemble the geometry attribute into x, y and z and rebuild it.    

# Example 1  - a shapefile of 3 new trash bins     

## The Data      

Table trashdatatable  
 
| id | model |brand|installed|installer|material| geom |   
| ---- | ---- |  ---- |  ---- |  ---- |  ---- |  ---- |   
|1|L & T | City 30 | 2017-07-15 | Guybrush Threepwood | wood | 0101000020270F00004260E576244D7841C74B37E119785941| 
|2|L & T | City 100 | 2017-07-15 | Elaine Marley | steel |  0101000020270F00007368915B0B4E78418D976E4A0B835941| 
|3| L & T | City 60 | 2017-07-15 | LeChuck | plastic | 0101000020270F00003BDF4FD50A4E78417B14AE5718835941|    


## Extracting x,y,z and creating a temporary table      
    CREATE TABLE temp_trash_table AS     
        SELECT id,     
               ST_X(trashdatatable.geom) AS X1, --point x  
               ST_Y(trashdatatable.geom) AS Y1, -- point y
               ST_Z(trashdatatable.geom) AS Z1 -- returns null if not available
        FROM trashdatatable;     



## Creating a new multipoint geometry from x, y and z columns and INSERTing into asm.Asset -table.   

    INSERT INTO asm."Asset" (dataid , geom_point)   
                SELECT id,   
                       ST_Collect(ST_SetSRID(ST_MakePoint(cast(x as double precision),   
                                                          cast(y as double precision),   
                                                          cast(z as double precision),0.0),3879))     
    	    FROM temp_trash_table   
            GROUP BY id;



## Inserting into TrashEquipment table from Trashdatatable and asm.Asset     

    INSERT INTO equipments."TrashEquipment" ( model , brand , installed , installer , material, gid_Asset)
                SELECT t.model, t.brand, t.installed, t.installer, t.material, a.gid
                FROM trashdatatable t
                JOIN asm."Asset" a  ON (a.dataid = t.id);    

   
Notice that all the data was written into the Equipment table as well.   