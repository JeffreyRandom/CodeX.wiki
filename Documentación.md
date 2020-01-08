# Lista de TODOS los comandos.
* [Ayuda](#ayuda)
* [Auto Role](#auto-role)
  * [Agregar](#agregar-add)
  * [Eliminar](#eliminar-remove)
* [MuteSync](#mute-sync)
* [Config](#config)
  * [Sets](#sets)
    * [Auto Mod](#auto-mod)
      * [Mute](#mute)
      * [Kick](#kick)
      * [Ban](#ban)
    * [Admin Role](#admin-role)
    * [Mod Role](#mod-role)
    * [Mute Role](#mute-role)
    * [Logging](#logging)
      * [Canal de logs](#canal-de-logs)
* [Install](#install)

> El uso de cada comando estará al final de la explicación del mismo y se usarán los `<>` para referirse a lo obligatorio, `()` a lo opcional y `||` para referirse a "o". Estos símbolos no se deberán usar a la hora de ejecutar el comando.
# Ayuda
Este es el comando en el cual se explicarán los comandos sin la necesidad de abrir la Wiki.

> Uso: /ayuda (ch || channel || canal)

# Auto Role
Esta función / comando del bot servirá para que los usuarios, por medio de reacciones se den roles. 

> Uso: /autorole <**[add](#agregar-add)** || **[remove](#eliminar-remove)**> (ID de AutoRole en caso de eliminar) <@role || ID> <:emoji:> <#canal donde está el mensaje a reaccionar || ID> <**[ID del Mensaje](https://support.discordapp.com/hc/es/articles/206346498--D%C3%B3nde-puedo-encontrar-mi-ID-de-usuario-servidor-mensaje)**>

## Agregar (add)
Se agrega un nuevo Rol x Reacción.
> Ejemplo de uso: /autorole add @Vip :sparkler: #vip-zone 591368251225662670

## Eliminar (remove)
Se elimina un Rol x Reacción.
> Ejemplo de uso: /autorole remove 4125

# Mute Sync
Este comando sincronizará el rol que esté configurado con [`/config muterole`](#mute-role) en todos los canales del servidor, útil cuando hay muchos canales en un servidor y se quiere evitar que un usuario muteado pueda hablar por error de permisos.

> Uso: /mutesync

# Config
Este comando se usa para configurar los parámetros y la forma en que quieres que el bot se comporte en el servidor.

> Uso: /config <[set](#sets)>

## Sets
Existen 6 posibles sets [`prefix`](#prefix), [`automod`](#auto-mod), [`adminrole`](#admin-role), [`modrole`](#mod-role), [`muterole`](#mute-role) y [`logging`](#logging).

Pero...

* ¿Qué son los `sets`?

Los `sets` son las posibles configuraciones que el bot tiene. A continuación explico qué es cada una.

## Prefix
Este será el prefijo con el que se ejecutarán los comandos.

*El prefijo predeterminado es `/`*

> Uso: /config prefix <**Nuevo prefijo**>

## Auto-Mod
Es una configuración alternable, *0 o 1*, *sí o no*.

Dependiendo de la configuración establecida. El bot tomará medidas cuando un usuario llegue a una cantidad X de warns.

> Uso:  /config automod <Sí || No || S || N>
---
> Estas acciones se pueden configurar en /config automod <**Número de warns**> <[Acción](#acciones)>

### Acciones
Hay 3 posibles acciones con respecto al Auto-Mod: [`mute`](#mute), [`kick`](#kick) y [`ban`](#ban)

### Mute
Se le da un [rol especial](#mute-role) sin ningún permiso a un usuario con el fin de que no pueda hablar en ningún canal. Es posible hacer que el mute sea temporal poniendo el tiempo deseado del mute.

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
Se banea al usuario del servidor, y al igual que el [muteo](#mute), puede ser temporal.

**Ejemplo: 1h, 5d, 2m, 2s, etc.**
> 1 hora, 5 días, 2 minutos, 2 segundos.

---
> Uso: /config automod <#> ban (tiempo del ban)

## Admin Role
Este es el rol de Administrador que está en tu servidor. Se usará para determinar que usuarios pueden usar ciertos comandos.

> Uso: /config adminrole <@role || ID del Rol>

## Mod Role
Este es el rol de Moderación que está en tu servidor. Este rol lo deberán tener los moderadores de tu servidor para que puedan usar ciertos comandos.

> Uso: /config modrole <@role || ID del Rol>

## Mute Role
Este es el rol que se le dará a los usuarios que sean muteados.

*Se sugiere hacer el role con ningún permiso y luego ejecutar el comando [`/mutesync`](#mute-sync).*

> Uso: /config muterole <@role || ID del Rol>

## Logging
Es una configuración alternable como Auto-Mod. *0 o 1*, *sí o no*.

Dependiendo de la configuración, el bot enviará logs a un canal determinado 

> Uso: /config logs <Sí || No || S || N>

---
### Canal de logs
El canal de los logs puede ser cambiado usando:

> /config logs <#canal || ID del canal>

### Tipos de logs
Los tipos de logs **se podrán** seleccionar usando:

> /config logs type <[tipo](coming-soon)>

# Install
Este comando se usa para crear el documento de configuraciones en la base de datos en caso de que este falte por algún fallo.

**Se necesita el PERMISO de Administrador para poder usar este comando.**
> Uso: /install