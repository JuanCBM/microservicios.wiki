Eureka es un servidor de registro.
* Es necesario añadir la librería JAXB si el jdk > 8.
* Se trata de un servidor de nombres, añadimos los microservicios como clientes.
* El puerto por defecto es 8761.
* Cada 30 segundos los microservicios mandan información al servidor de que están correctos. Si pasan 90 segundos sin mandar el mensaje, se eliminan del registro. Para volver deben mandar 3 mensajes de "OK", es decir 60 segundos (jeje, el tema de los intervalos es curioso 0-30-60).
* Ribbon se encuentra implícito en Eureka.
* Tras la implementación de Eureka,desacoplamos las direcciones físicas y puertos definidos para el uso de Ribbon.
* Cuando lanzas un microservicio manda una señal o "latido de corazón" en inglés "heartbeat" y se registra de forma automática.

### Escalar con puertos dinámicos.
* Mediante configuración de los properties es posible conseguir que se asigne un puerto automático a un microservicio que deseamos escalar y lanzar por tanto muchas instancias. 