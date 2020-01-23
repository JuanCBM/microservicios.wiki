* Permite comunicar los microservicios.
* Existen dos formas de comuniarlos
1. Http RestTemplate
2. Feign de Netflix

* Si tengo dos servicios que implementan la misma interfaz, puedo diferenciar cual quiero que se utilice mediante:
 * * * * * * Anotación @Primary en el serviceImpl que deseo utilizar
 * Anotación @Qualifier ("nombreService") con el nombre del servicio @Service("nombreService"). Por defecto es el nombre del servicio con minúscula la primera letra.