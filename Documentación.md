* [Config](#config)
  * [Sets](#sets)

> El uso de cada comando estará al final de la explicación del mismo y se usarán los `<>` para referirse a lo obligatorio, `()` a lo opcional y `||` para referirse a "o". Estos símbolos no se deberán usar a la hora de ejecutar el comando.

# Config
Este comando se usa para configurar los parámetros y la forma en que quieres que el bot se comporte en el servidor.

---
> Uso: /config <[set](#sets)>

## Sets
Existen 4 posibles sets [`automod`](#auto-mod), [`adminrole`](#adminrole), [`modrole`](#modrole) y [`logging`](#logging).

Pero...

* ¿Qué son los `sets`?

Los `sets` son las posibles configuraciones que el bot tiene. A continuación explico qué es cada una.

### Auto-Mod
Es una configuración alternable, *0 o 1*, *sí o no*.

Dependiendo de la configuración establecida. El bot tomará medidas cuando un usuario llegue a una cantidad X de warns.

> Estas medidas se pueden configurar en /config automod <**Número de warns**> <[Acción](#acciones)>
---
> Uso:  /config automod <Sí || No || S || N>

### Acciones
Hay 3 posibles acciones con respecto al Auto-Mod: [`mute`](#mute), [`kick`](#kick) y [`ban`](#ban)

### Mute
Se le da un rol especial sin ningún permiso a un usuario con el fin de que no pueda hablar en ningún canal. Es posible hacer que el mute sea temporal poniendo el tiempo deseado del mute.

**Ejemplo: 1h, 5d, 2m, 2s, etc.**
> 1 hora, 5 días, 2 minutos, 2 segundos.

---
> Uso: /config automod <#> mute (tiempo del mute)

### Kick
(No recomendado)

Se expulsa al usuario del servidor. Este puede volver a entrar a menos que sea [baneado](#ban).

---
> Uso: /config automod <#> kick

### Ban
Se banea al usuario, al igual que el [muteo](#mute), puede ser temporal.

**Ejemplo: 1h, 5d, 2m, 2s, etc.**
> 1 hora, 5 días, 2 minutos, 2 segundos.

---
> Uso: /config automod <#> ban (tiempo del ban)