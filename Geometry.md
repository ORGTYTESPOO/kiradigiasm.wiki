Extracting x,y,z    
`SELECT ST_X(table.geom) AS X1, --point x`   
`ST_Y(table.geom) AS Y1 -- point y`
`FROM table;`   

Creating a new geometry from x, y and z columns.
