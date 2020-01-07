* [Config](#config)
  * [Sets](#sets)
# Config
Este comando se usa para configurar los parámetros y la forma en que quieres que el bot se comporte en el servidor.

> Uso: /config <[set](#sets)>

## Sets
Existen 4 posibles sets [`automod`](#auto-mod), `adminrole`, `modrole` y `logging`.

Pero...

* ¿Qué son los `sets`?

Los `sets` son las posibles configuraciones que el bot tiene. A continuación explico qué es cada una.

### Auto-Mod
Es una configuración alternable, *0 o 1*, *sí o no*.

Dependiendo de la configuración establecida. El bot tomará medidas cuando un usuario llegue a una cantidad X de warns.

> Estas medidas se pueden configurar en /config automod <**Número de warns**> <[Acción](#acciones)>

### Acciones
Hay 3 posibles acciones con respecto al Auto-Mod: `[mute](#mute)`, `[kick](#kick)` y `[ban](#ban)`

### Acciones