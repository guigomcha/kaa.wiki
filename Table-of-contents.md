2. What is Kaa
2.1 Concept of Endpoint
2.2 Integration of protocols


1 Node-Red

Node-RED fue desarrollado originalmente por IBM, pero luego se firmó con la Fundación JS y está disponible bajo licencia Apache 2.0. Node-RED es una arquitectura basada en actores que utiliza programación basada en Flow para conectar dispositivos de hardware, API y servicios en línea. Node-RED ofrece prototipos rápidos, integración única de inyecciones en redes sociales, plantillas basadas en eventos e interacción en tiempo real con dispositivos físicos.
Node-RED utiliza protocolos de red comunes como WebSockets, TCP y MQTT. Node-RED ofrece soporte para la implementación de métodos de cifrado Bcryptjs y AES para la comunicación.

1.1 Arquitectura
Node-RED está construido sobre Node.js y el motor JavaScript V-8 de Google. Node-RED tiene las siguientes características, como ser controlado por eventos, tener un modelo sin bloqueo, colas de eventos de un solo subproceso y NPM. NPM es un administrador de paquetes de JavaScript utilizado para descargar módulos y permite la integración de otros módulos en la interfaz de usuario del navegador.

La interfaz de usuario del navegador es una representación visual de un flujo donde las plantillas de nodo de arrastrar y soltar pueden conectarse entre sí. Cada plantilla de nodo es un conjunto predefinido de código JavaScript que está diseñado para realizar funciones específicas de acuerdo con los valores definidos por el usuario o la funcionalidad del dispositivo. Las plantillas de nodo se almacenan en la paleta de nodos que se divide en grupos definidos como entrada, salida o función. Los nodos de entrada y salida pueden variar de inyecciones a tipos de conexión como TCP, WebSockets o MQTT. Los nodos de función permiten funciones definidas por el usuario, interruptores, retrasos y disparadores para la interacción entre los nodos de salida y entrada. La interfaz de usuario del navegador también actúa como punto de ejecución y de confirmación para flujos al tiempo de ejecución.

2 Kaa 

Kaa es una plataforma de código abierto diseñada para construir soluciones IoT de extremo a extremo y es administrada por KaaIoT Technologies y Cybervision Inc. Es una plataforma basada en Apache que utiliza una GUI de página web para la creación de esquemas de entrega de datos, generación de SDK de punto final y proporciona Soporte para múltiples inquilinos en servidores. La arquitectura utilizada en Kaa se basa en SOA de tres y cuatro capas. Esto significa que es posible interactuar con puntos finales a través de dispositivos de puerta de enlace, así como abordarlos directamente a través del servidor Kaa. Kaa admite la implementación de SDK de punto final para lenguajes de desarrollo como C ++, C y Java. Kaa es agonista en el transporte y ofrece soporte de una amplia gama de protocolos de red, por ejemplo HTTP, CoAP, WebSockets, TCP y el protocolo de publicación / suscripción asincrónico de IBM llamado Message Queue Telemetry Transport (MQTT). Kaa utiliza métodos de encriptación RSA y AES para protocolos de red relevantes.

2.1 Arquitectura

Un servidor que ejecuta la plataforma Kaa se llama Nodo Kaa que consta de tres servicios: servicios de Control, Operaciones y Bootstrap (ver Figura 2.3). Los nodos Kaa también se pueden combinar para formar un clúster Kaa usando Apache ZooKeeper y una base de datos [14]. El servicio de Control es responsable de administrar los datos generales del sistema, la interfaz de usuario web y enviar notificaciones al servicio de operación. El servicio de control también es responsable de la comunicación con ZooKeeper. ZooKeeper proporciona al servicio de control información sobre los servicios operativos disponibles. Cuando los nodos Kaa se ejecutan en un clúster, el servicio de control de un nodo se establece como activo y los demás se configuran en modo de espera. Si el servicio activo deja de responder, ZooKeeper designa y notifica a otro servicio de control de Nodos disponible para convertirse en el nuevo servicio activo. El servicio de operación es responsable de comunicarse simultáneamente con múltiples puntos finales. Su tarea principal es manejar y procesar datos de dispositivos de punto final, como solicitudes de registro y encargarse de la entrega de notificaciones.
 
El servicio Bootstrap se utiliza para dirigir puntos finales al servicio de operación relevante, así como para proporcionar información sobre los parámetros de conexión.

2.2 Componentes de Kaa-SDK

El concepto clave de Kaa es el SDK de punto final, que es una biblioteca que proporciona servicios de comunicación, autenticación, cálculo de datos y cifrado. El SDK de punto final se genera en el servidor y luego se integra en una aplicación o dispositivo. El SDK de punto final se genera junto con un esquema definido por el usuario o un esquema de tipo común (CT) para la entrega de datos. Los esquemas utilizados en Kaa se basan en el formato Apache Avro y se identifican mediante el uso de un nombre exclusivo completo (FQN). Cada esquema es una representación de los tipos de datos esperados basados ​​en los tipos primitivos de Avro, el tipo de versión y el FQN. Los esquemas y CT se almacenan en un repositorio basado en servidor que se llama Common Type Library (CTL) que permite la reutilización y el control de versiones. El subsistema Kaa Events basado en el SDK de punto final se utiliza para generar eventos en tiempo real en el punto final, como el envío o la recepción. Cada evento se basa en una clase de evento particular (EC) que utiliza un CT definido para la entrega de datos. EC se agrupan en familias de clase de evento (ECF) y se registran dentro del inquilino de Kaa. Se puede acceder a la funcionalidad de Kaa Events utilizando la fábrica ECF junto con objetos ECF específicos y oyentes relevantes.

3 Una descripción comparativa de los atributos Kaa y Node-RED

Kaa y Node-Red utilizan tipos de arquitectura fundamentalmente diferentes que dan como resultado diferentes soluciones para los métodos de descubrimiento de dispositivos. Estos métodos de descubrimiento son un factor clave para las limitaciones en las opciones de desarrollo, como lenguajes de programación, protocolos de comunicación compatibles, opciones de creación de perfiles y niveles de cifrado. En la siguiente tabla se muestra una descripción general de las diferencias y atributos fundamentales de cada plataforma.

El comparativo entre Kaa y Node-RED es el siguiente:

                       Kaa                                 Node-RED
Arquitectura	       SOA                                 Actor
GUI/Dashboard	       Yes                                 Yes
Discovery	       Embedding Endpoint	           None
Lenguaje de desarrollo C++/C/Java	                   JavaScript
Encriptación	       RSA, AES                            Bcryptjs & AES
Comunicación 	       HTTP, CoAP, MQTT, WebSockets, TCP   MQTT, WebSockets, TCP
protocols
Perfil y Agrupación   Yes                                 No

* Implementación de usuario no predeterminada		


