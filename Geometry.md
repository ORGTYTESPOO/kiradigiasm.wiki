SELECT ST_X(varuste.geom) AS X1, --point x
ST_Y(varuste.geom) AS Y1, varuste.geom FROM public.varuste;

