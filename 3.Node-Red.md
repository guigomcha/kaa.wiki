1 Node-Red

Node-RED fue desarrollado originalmente por IBM, pero luego se firmó con la Fundación JS y está disponible bajo licencia Apache 2.0. Node-RED es una arquitectura basada en actores que utiliza programación basada en Flow para conectar dispositivos de hardware, API y servicios en línea. Node-RED ofrece prototipos rápidos, <ins>integración única de inyecciones en redes sociales</ins>, plantillas basadas en eventos e interacción en tiempo real con dispositivos físicos.
Node-RED utiliza protocolos de red comunes como WebSockets, TCP y MQTT. <ins>Node-RED ofrece soporte para la implementación de métodos de cifrado Bcryptjs y AES para la comunicación.</ins>

1.1 Arquitectura
Node-RED está construido sobre Node.js y el motor JavaScript V-8 de Google. Node-RED tiene las siguientes características, como ser controlado por eventos, tener un modelo sin bloqueo, colas de eventos de un solo subproceso y NPM. NPM es un administrador de paquetes de JavaScript utilizado para descargar módulos y permite la integración de otros módulos en la interfaz de usuario del navegador.

La interfaz de usuario del navegador es una representación visual de un flujo donde las plantillas de nodo de arrastrar y soltar pueden conectarse entre sí. Cada plantilla de nodo es un conjunto predefinido de código JavaScript que está diseñado para realizar funciones específicas de acuerdo con los valores definidos por el usuario o la funcionalidad del dispositivo. Las plantillas de nodo se almacenan en la paleta de nodos que se divide en grupos definidos como entrada, salida o función. Los nodos de entrada y salida pueden variar de inyecciones a tipos de conexión como TCP, WebSockets o MQTT. Los nodos de función permiten funciones definidas por el usuario, interruptores, retrasos y disparadores para la interacción entre los nodos de salida y entrada. La interfaz de usuario del navegador también actúa como punto de ejecución y de confirmación para flujos al tiempo de ejecución.



