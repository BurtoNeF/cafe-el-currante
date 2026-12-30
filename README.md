# Café "El currante" carreras para vagos

Juego de carreras de monoplazas en 3D para el navegador, en móvil y ordenador. Gran Premio con salida de boxes, clasificación y cuatro vueltas, práctica libre, vuelta rápida y salas para correr con amigos.

## Publicarlo con GitHub Pages

1. Crea un repositorio nuevo y sube todos los archivos de esta carpeta a la raíz.
2. Entra en **Settings → Pages**.
3. En **Source** elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Pulsa **Save**.
4. En uno o dos minutos el juego estará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

## Salas

Los coches se comunican por MQTT sobre WebSocket mediante servidores públicos (HiveMQ y EMQX), sin garantía de servicio.

## Acceso

El juego va cifrado en `juego.dat` y solo se abre con la contraseña del grupo. No escribas la contraseña en este repositorio: es público.

## Créditos

Circuito de Santa Ponça: © colaboradores de OpenStreetMap (ODbL). Hecho con three.js (licencia MIT) y la tipografía Saira (licencia SIL OFL).
