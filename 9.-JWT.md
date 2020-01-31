Utiliza el standard RFC 7519
* Usuario manda un codigo alfanumerico
* El servidor lo valida y comprueba si está en el sistema y permite ver si tiene el perfil para acceder a las rutas.

Es compacto en caracteres, se pueden enviar a través de petición Web, en la cabecera HTTP.
Es autónomo, contiene toda la información sobre el usuario. No se requiere guardar nada en el servidor ni realizar consultas.
Es manipulable, en él no se puede mandar contraseñas ni información sensible.
Se suele asignar un tiempo de expiración o caducidad. Dependiendo del contexto de la aplicación (1h-4h).

Es Stateless, siempre que queramos acceder a una información del backend, deberemos mandar el token.

---------------------------------------------------------------------------------------------------------------------

- Usuario hace login con usuario y password.
- Servidor valida a través del Oaut2 y crea un JWT con un Secret.
- Cliente almacena en Sesión (Sesión: alcance del navegador si cerramos se pierde. Guardamos en localstorage se guarda en el ordenador y aunque cerremos se mantiene) el token y lo utiliza, para pedir información

---------------------------------------------------------------------------------------------------------------------

- Cliente envía en las cabeceras de petición HTTP JWT
- Servidor valida el token. 
- Servidor obtiene datos del usuario (Claims)
- Servidor verifica (Claims) permisos y roles.
- Servidor retorna información

---------------------------------------------------------------------------------------------------------------------

Dispone de tres partes, 
- Header: Algoritmo de condificación y tipo.
- Payload: Datos o información del usuario.
- Verify signature: Firma, dispone de un código secreto y lo hace seguro, permite saber si el JWT ha sido modificado.



