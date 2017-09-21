## Selite / Description
* Asset -tietokantataulu on koko tietokannan ydin. Taulu sisältää kaikki infraomaisuudet, kuten tiet, viheralueet, varusteet ja kasvillisuuden. Kaikki muut infraomaisuuden tietokantataulut yhdistyvät tähän tauluun. Näin tietokantaan on helppo lisätä uusi tietokantataulu tai jakaa/yhdistää vanhoja.

* The Asset table is the heart of the database. It contains all infra assets like roads, greens, equipment and vegetation. All other Physical Asset tables link to this table. This way it is easy to add new asset group tables or divide/combine old ones when it is needed.      

The table holds attributes that all assets have in common.   
For instance they all have a name, some status, an address, a condition etc.    

The attributes explained 
* [gid](gid) 
* [Name](Name)
* [geom_poly](geom_poly)
* [geom_line](geom_line)
* [geom_point](geom_point)
* [landuse](https://github.com/ORGTYTESPOO/kiradigiasm/wiki/landuse)
* [landusetype](https://github.com/ORGTYTESPOO/kiradigiasm/wiki/landusetype)
* [address](address)
* [ValidFrom](ValidFrom) 
* [ValidTo](ValidTo)
* [winterMaintenance](https://github.com/ORGTYTESPOO/kiradigiasm/wiki/winterMaintenance)
* [addressNumber](addressNumber)
* [status](https://github.com/ORGTYTESPOO/kiradigiasm/wiki/assetStatus)
* [note](note)
* [additionalInfo](additionalInfo)
* [partClass](partClass)
* [planNumber](https://github.com/ORGTYTESPOO/kiradigiasm/wiki/planNumber)
* [condition](condition)