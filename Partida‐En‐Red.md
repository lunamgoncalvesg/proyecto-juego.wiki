# Partida en red

El modo en red necesita dos computadoras con el juego y un servidor. El servidor puede ejecutarse en una de esas computadoras o en una tercera. Acepta hasta dos jugadores y utiliza el puerto TCP **54555**.

## Iniciar una partida

1. En la computadora que hará de servidor, ejecutá `iniciar-servidor.bat`. Se necesita Java; Gradle puede descargar dependencias la primera vez.
2. Permití conexiones TCP entrantes al puerto `54555` en el firewall de esa computadora.
3. Si los jugadores están fuera de la red local, configurá también el reenvío del puerto en el router.
4. En ambas computadoras, abrí el juego y elegí **JUGAR** → **EN DOS COMPUTADORAS**.
5. Escribí la dirección IP o el nombre de host del servidor y seleccioná **CONECTAR**.
6. Cuando aparezca **Rival conectado**, continuá. Cada persona elige un personaje.
7. En la pantalla de instrucciones, ambas personas deben presionar **JUGAR** para iniciar el combate.

El primer cliente que se conecta juega como jugador 1, a la izquierda. El segundo juega como jugador 2, a la derecha. Si alguien se desconecta, la partida termina y el rival vuelve al menú.