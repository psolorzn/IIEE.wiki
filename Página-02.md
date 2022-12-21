## Nuevo nueva página


***

_Hola_

`codigo aqui`

`select a.codmod, b.ie, c.nivel, count(a.codmod) as cantidad from msolicitudes a JOIN matri01 b ON a.codmod = b.codmod join niveles c on b.nivel = c.idnivel group by a.codmod having count(a.codmod)>0`