# Defensa · Variante 3
## Paso 1 · La avería
- Pruebas que se pusieron en rojo: Da fallo el A4 completo, el A6C y el A8
- Qué miré para encontrarla (orden y lo que vi): Mire el fichero fw/nftables.conf
- Qué estaba mal y por qué rompía esas pruebas: Habia una regla DROP entre WAN y DMZ (la calle y la tienda)
- Cómo lo arreglé: Borrandola.

## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala): iifname $VPN oifname $DMZ ip saddr $COMERCIAL ip daddr $TIENDA tcp dport 80 accept comment "Defensa SAD"
- En qué tabla y cadena, y por qué ahí: En la tabla bodega donde se ponen las reglas, porque ahi se dice quién puede PASAR de una zona a otra
- Lo que sale en la comprobación: Tienda online de Bodegas Atlantico · producto
- Pruebas del comprobador que cambian, y por qué: No cambia ninguna, en el comprobar b no habia ningun fallo, lo tenia que comprobar a traves de ./lab.sh comercial y ejecutar curl -s --max-time 3 http://172.16.20.10:80
