Kaa y Node-Red utilizan tipos de arquitectura diferentes que dan como resultado diferentes soluciones para los métodos de descubrimiento de dispositivos. Estos métodos de descubrimiento son un factor clave para las limitaciones en las opciones de desarrollo, como lenguajes de programación, protocolos de comunicación compatibles, opciones de creación de perfiles y niveles de cifrado. En la siguiente tabla se muestra una descripción general de las diferencias y atributos fundamentales de cada plataforma.


|                       | Kaa   |                Node-RED |
| --------------------- | ------------ | ------------- |
Arquitectura	       | SOA                                | Actor
GUI/Dashboard	       | Yes                                | Yes
Discovery	       |Embedding Endpoint	           | None
Lenguaje de desarrollo |C++/C/Java	                   | JavaScript
Encriptación	       |RSA, AES                           |  Bcryptjs & AES
Protocolos de comunicación|HTTP, CoAP, MQTT, WebSockets, TCP  | MQTT, WebSockets, TCP
Perfil y Agrupación  | Yes                                | No


**TODO: Falta sacarle información a la tabla. ¿que significa todo esto? ¿algo relevate?**