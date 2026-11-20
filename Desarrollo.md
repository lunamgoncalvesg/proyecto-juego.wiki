# Desarrollo

El proyecto está dividido en tres módulos principales:

- `core`: lógica del juego, pantallas, personajes, combate y cliente de red.
- `lwjgl3`: lanzador de escritorio.
- `server`: servidor que recibe las conexiones y simula el combate en red.

El código del juego se encuentra en `core/src/main/java/com/proyecto/juego`. Los recursos gráficos y de audio están en `assets`.

## Requisitos

Se requiere Java 17 o superior para ejecutar el juego.

## Ejecutar

Para iniciar el JAR desde PowerShell:

```powershell
java -jar Proyecto-Juego-1.0.1.jar