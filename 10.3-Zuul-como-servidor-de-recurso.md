Configuraremos Zuul (nuestra puerta de enlace a los microservicios) como servidor de recursos:

* Se encarga de proteger los accesos a los diferentes microservicios
* Dar acceso a los usuarios a través del token.
* Validar que el token es el correcto con la misma firma generada en el servidor de autenticación.

* Utilizaremos una clase configuración donde:
  * Protegeremos rutas/ endpoints con `authorizeRequests` utilizando `antMatchers`. Se debe colocar las rutas de más específicas (más concretas) a más generéricas.
  * Configuraremos el token.
de forma muy parecida a lo hecho en Oauth.

