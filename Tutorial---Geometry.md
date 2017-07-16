# **Points**   

# Some ERRORS that might come up   

`ERROR: Geometry type (Point) does not match column type (MultiPoint)`   
Trying to insert geometry from table a to table b when table a has POINT and table b has MULTIPOINT   

`ERROR: Column has Z dimension but geometry does not`   
Using ST_Multi works only for 2D geometry:   

To be sure you might want to dissemble the geometry attribute into x, y and z and rebuild it.    

# Example 1  - a shapefile of 3 new trash bins     

## 1. The Data      

Table trashdatatable  
 
| id | model |brand|installed|installer|material| geom |   
| ---- | ---- |  ---- |  ---- |  ---- |  ---- |  ---- |   
|1|L & T | City 30 | 2017-07-15 | Guybrush Threepwood | wood | 0101000020270F00004260E576244D7841C74B37E119785941| 
|2|L & T | City 100 | 2017-07-15 | Elaine Marley | steel |  0101000020270F00007368915B0B4E78418D976E4A0B835941| 
|3| L & T | City 60 | 2017-07-15 | LeChuck | plastic | 0101000020270F00003BDF4FD50A4E78417B14AE5718835941|    


## 2. Extracting x,y,z and creating a temporary table  

### 2.1. If you are lucky enough to have a simple POINT the following works:       
    CREATE TABLE temp_trash_table AS     
        SELECT id,     
               ST_X(trashdatatable.geom) AS X1, --point x  
               ST_Y(trashdatatable.geom) AS Y1, -- point y
               ST_Z(trashdatatable.geom) AS Z1 -- returns null if not available
        FROM trashdatatable;     

### 2.2. Otherwise we need some extra steps:   

ST_AsText returns MULTIPOINT(first_coord second_coord)   

    SELECT ST_AsText(geom) FROM public.varuste;

You'd get a listing like this 

    MULTIPOINT(25477715.584 6680765.681)
    MULTIPOINT(25477676.761 6680732.478)
    ...

We want the position of first bracket '(' which in this case is always 11   

    SELECT position('(' in ST_AsText(geom)) FROM public.varuste;   

We also want to know where there's a space btw the coords   

    SELECT position(' 6' in ST_AsText(geom)) FROM public.varuste;

This char index varies as some coordinates have decimals and others don't   
So we cut the string from index 12 since it is the next character after '(' that was 11   

    SELECT substring(ST_AsText(geom) from 12 ) FROM public.varuste;   

This would return us   

    25477715.584 6680765.681)   
    25477676.761 6680732.478)   
    25477676 6680730.847)   

Not ok though, we want to extract both x and y separately   
We have to make our code a bit more dynamic   
    SELECT substring(ST_AsText(geom) from position('(' in ST_AsText(geom))+1 ) FROM public.varuste;   

And add the space location   
The substring function works as follows: **substring**(the_string **FROM** index_to_start **FOR** length_of_substring)   
**length_of_substring**  = index of ' 6' - index of '(' e.g. 24-11   

    SELECT substring(ST_AsText(geom) from position('(' in ST_AsText(geom) )+1   
                     FOR position(' 6' in ST_AsText(geom))-position('(' in ST_AsText(geom))  
                     ) 
    FROM public.varuste;   


## 3. Creating a new multipoint geometry from x, y and z columns and INSERTing into asm.Asset -table.   

    INSERT INTO asm."Asset" (dataid , geom_point)   
                SELECT id,   
                       ST_Collect(ST_SetSRID(ST_MakePoint(cast(x as double precision),   
                                                          cast(y as double precision),   
                                                          cast(z as double precision),0.0),3879))     
    	    FROM temp_trash_table   
            GROUP BY id;



## 4. Inserting into TrashEquipment table from Trashdatatable and asm.Asset     

    INSERT INTO equipments."TrashEquipment" ( model , brand , installed , installer , material, gid_Asset)
                SELECT t.model, t.brand, t.installed, t.installer, t.material, a.gid
                FROM trashdatatable t
                JOIN asm."Asset" a  ON (a.dataid = t.id);    

   
Notice that all the data was written into the Equipment table as well.   