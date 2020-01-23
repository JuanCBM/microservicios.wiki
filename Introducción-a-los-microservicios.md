# Microservicios
Los microservicios disponen de una serie de características:
* Permiten dividir por funcionalidad
* Son independientes
* Es posible comunicar entre ellos mediante Protocolo Http (Api Rest)
* Desacoplan puerto e ip, denominado autodescubrimiento.

Estructura:
                         --> MicroServicio 1
                                 |
[SERVIDOR DE NOMBRES]    --> MicroServicio 2
                                 |
                         --> MicroServicio 3

El servidor de nombres otorga un id a los microservicios y al conectarse obtienen información del resto de microservicios

* Escalado, contratar más instancias en periodos de más carga
* Tolerancia a fallos, en caso de error, otro microservicio es capaz de facilitar la solución
* Balanceo de cargas entre instancias de un mismo microservicio
* Configuración centralizada, cada microservicio puede tener diferentes perfiles (des, pre, pro)
