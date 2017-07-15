Extracting x,y,z    
`SELECT ST_X(table.geom) AS X1, --point x`   
`ST_Y(table.geom) AS Y1 -- point y`
`FROM table;`   

Creating a new geometry from x, y and z columns into asm.Asset -table.   

    `INSERT INTO asm."Asset" (dataid, geom_point)`   
    `            SELECT id,`   
    `                   ST_Collect(ST_SetSRID(ST_MakePoint(cast(x as double precision),`   
    `                                                      cast(y as double precision),`   
    `                                                      cast(z as double precision),0.0),3879))`      
    `	    FROM data_loading_table`   
    `       GROUP BY id;`   


   
