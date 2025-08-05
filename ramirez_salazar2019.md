# **Resumen Técnico del Trabajo de Grado: Modelo de Arquitectura para la Empresa Conexia** {ignore=true}

## **Índice de Navegación** {ignore=true}

[TOC]

***

### **1. Título Completo**
Propuesta de modelo de arquitectura distribuida en microservicios para la gestión de prestaciones de salud en la empresa Conexia sede Bogotá (Ramírez Carvajal & Salazar Álvarez, 2019, p. 1).

### **2. Tipo de Documento**
Trabajo para optar al título de Ingeniero de sistemas (Tesis de Pregrado) (Ramírez Carvajal & Salazar Álvarez, 2019, p. 2).

### **3. Autores**
*   Diego Alexander Ramírez Carvajal
*   Juan David Salazar Álvarez

### **4. Año de Publicación**
2019

### **5. Institución Académica**
Universidad Cooperativa de Colombia, Facultad de Ingeniería, Ingeniería de Sistemas (Ramírez Carvajal & Salazar Álvarez, 2019, p. 1).

### **6. Resumen Original**
El documento no contiene una sección de Resumen o Abstract formal.

### **7. Objetivos**

#### **7.1. Objetivo General**
Proponer un modelo de arquitectura distribuida en microservicios para la gestión de prestaciones de salud en la empresa Conexia sede Bogotá (Ramírez Carvajal & Salazar Álvarez, 2019, p. 3).

#### **7.2. Objetivos Específicos**
*   Comparar el uso de arquitecturas monolíticas frente al uso de arquitecturas basadas en microservicios para el desarrollo de aplicaciones web complejas.
*   Definir un modelo estándar basado en microservicios para el desarrollo de nuevos componentes de software dentro de la empresa.
*   Justificar los beneficios que se obtienen a nivel técnico y productivo al adoptar el uso de arquitecturas basadas en microservicios (Ramírez Carvajal & Salazar Álvarez, 2019, p. 3).

### **8. Pregunta de Investigación**
El documento plantea la siguiente pregunta directriz: "¿Cómo se puede modelar una arquitectura distribuida que solucione los problemas de escalabilidad, rendimiento y disponibilidad que presentan las arquitecturas monolíticas que existen actualmente en los softwares que ayudan a las instituciones de salud en la prestación de sus servicios?" (Ramírez Carvajal & Salazar Álvarez, 2019, p. 2).

### **9. Problemática Abordada**
Las aplicaciones monolíticas existentes en el sector salud, como las utilizadas por la empresa Conexia, enfrentan problemas significativos que limitan su eficacia y evolución. La problemática principal se desglosa en:

*   **Complejidad en el mantenimiento y despliegue:** La resolución de problemas simples en aplicaciones monolíticas requiere "reconstruir y redesplegar todo el aplicativo afectando la disponibilidad del servicio" (Ramírez Carvajal & Salazar Álvarez, 2019, p. 2).
*   **Problemas de escalabilidad y consumo de recursos:** Escalar un aplicativo monolítico exige tener múltiples instancias completas de la aplicación, lo que "requiere un mayor consumo de recursos limitados por factores económicos" (Ramírez Carvajal & Salazar Álvarez, 2019, p. 2).
*   **Alto riesgo de fallos:** El alto acoplamiento de los componentes en una arquitectura monolítica incrementa el riesgo de introducir nuevos fallos al realizar modificaciones o escalar (Ramírez Carvajal & Salazar Álvarez, 2019, p. 2).
*   **Dificultad de entendimiento y modificación:** A medida que las aplicaciones crecen, se han vuelto "más difíciles de entender y modificar", lo que impacta negativamente en el proceso de desarrollo (Ramírez Carvajal & Salazar Álvarez, 2019, p. 1).

### **10. Metodología Utilizada**
La propuesta se basa en el marco de trabajo **Scrum** como metodología de desarrollo ágil. Se describe como un "framework de gestión utilizado para administrar el desarrollo de productos complejos de manera adaptable, iterativa, rápida y flexible" (Ramírez Carvajal & Salazar Álvarez, 2019, p. 15). El enfoque metodológico incluye:

*   **Definición de roles:** Se conforman equipos con perfiles de Product Owner, Scrum Master, Development Team y Stake Holders (Ramírez Carvajal & Salazar Álvarez, 2019, p. 15).
*   **Uso de Historias de Usuario:** El backlog del producto se construye a partir de historias de usuario que describen las funcionalidades desde la perspectiva del usuario final, como la autenticación, búsqueda de afiliados, etc. (Ramírez Carvajal & Salazar Álvarez, 2019, pp. 16-18).
*   **Desarrollo Iterativo:** El trabajo se planifica en Sprints, que son ciclos de desarrollo con una duración definida, en los cuales se ejecutan las tareas planificadas (Ramírez Carvajal & Salazar Álvarez, 2019, p. 19).
*   **Eventos de Scrum:** Se contempla la realización de eventos como el Sprint Planning, Daily Standup y la Reunión Retrospectiva para gestionar el proceso de manera ágil y efectiva (Ramírez Carvajal & Salazar Álvarez, 2019, pp. 19-20).

### **11. Tecnologías, Modelos y Marcos Aplicados**

| Categoría | Tecnología/Modelo/Marco | Aplicación en el Proyecto |
| :--- | :--- | :--- |
| **Arquitectura Propuesta** | Arquitectura de Microservicios | Modelo central de la propuesta, diseñado para ofrecer escalabilidad, resiliencia y despliegue independiente (Ramírez Carvajal & Salazar Álvarez, 2019, p. 7). |
| **Framework Backend** | Spring Framework (Spring Boot) | Marco de trabajo principal para el desarrollo de los microservicios en lenguaje Java (Ramírez Carvajal & Salazar Álvarez, 2019, p. 8). |
| **Ecosistema de Microservicios** | Spring Cloud | Utilizado para implementar los patrones de arquitectura distribuida. Incluye componentes como: |
| | - Servidor de Configuración | Para la gestión centralizada de propiedades (Ramírez Carvajal & Salazar Álvarez, 2019, p. 23). |
| | - Servidor Gateway (Netflix Zuul) | Como punto de entrada único al sistema, gestionando el enrutamiento y la seguridad (Ramírez Carvajal & Salazar Álvarez, 2019, p. 24). |
| | - Servicio de Descubrimiento (Netflix Eureka) | Para el registro y localización dinámica de los microservicios (Ramírez Carvajal & Salazar Álvarez, 2019, p. 24). |
| | - Circuit Breaker (Netflix Hystrix) | Para la tolerancia a fallos y evitar la propagación de errores en cascada (Ramírez Carvajal & Salazar Álvarez, 2019, p. 24). |
| **Framework Frontend** | Vue.js | Framework progresivo para construir la interfaz de usuario (componente web) (Ramírez Carvajal & Salazar Álvarez, 2019, p. 9). |
| **Entorno de Ejecución Frontend** | Node.js | Entorno de ejecución de JavaScript necesario para el desarrollo del componente frontend (Ramírez Carvajal & Salazar Álvarez, 2019, p. 9). |
| **Base de Datos** | PostgreSQL | Sistema de gestión de bases de datos relacional para la persistencia de la información (Ramírez Carvajal & Salazar Álvarez, 2019, p. 8). |
| **Seguridad** | Spring Security, JWT (JSON Web Token) | Se utilizan para implementar la autenticación y autorización de usuarios en el sistema (Ramírez Carvajal & Salazar Álvarez, 2019, pp. 26, 36). |
| **Pruebas de API** | Postman | Herramienta utilizada para el testing de los API REST expuestos por los microservicios (Ramírez Carvajal & Salazar Álvarez, 2019, p. 9). |

### **12. Resultados Relevantes**
El trabajo es una "propuesta de modelo", por lo tanto, los resultados se centran en el diseño de la arquitectura y la demostración de su funcionamiento a través de la implementación de sus componentes en un entorno de desarrollo.

*   **Modelo de Arquitectura Detallado:** Se presenta un modelo completo de arquitectura de microservicios (Ilustración 3, p. 23) que incluye un *Discovery Service*, *Configuration Service*, *Gateway*, *Circuit Breaker* y una capa de servicios desacoplada, demostrando un diseño coherente y basado en patrones establecidos.
*   **Implementación y Configuración de Componentes:** El documento detalla paso a paso la implementación y configuración de cada componente clave del ecosistema Spring Cloud, incluyendo el servidor de configuración con un repositorio Git (p. 29), el servidor de descubrimiento Eureka (p. 31) y el servidor Gateway (p. 32).
*   **Pruebas de Funcionamiento de la Arquitectura:** Se demuestra la operatividad del modelo propuesto mediante pruebas funcionales. Se muestra el registro exitoso del servidor de configuración en Eureka (Ilustración 25, p. 49), la correcta autenticación de usuarios mediante Postman con la generación de un token JWT (Ilustración 29, p. 51) y la consulta de datos desde un microservicio (Ilustración 33, p. 54).
*   **Desarrollo de Interfaz de Usuario:** Se presenta una interfaz de usuario funcional desarrollada en Vue.js, que demuestra el consumo de los servicios del backend, incluyendo un login (Ilustración 36, p. 56) y un formulario para el registro de solicitudes de servicios (Ilustración 38-39, pp. 57-58).

### **13. Conclusiones y Recomendaciones Clave**
**Conclusiones:**
*   Cada componente creado en la arquitectura propuesta es totalmente independiente, permitiendo su configuración y ejecución sin afectar el funcionamiento de los demás (Ramírez Carvajal & Salazar Álvarez, 2019, p. 60).
*   Cada microservicio es integrable con otros componentes, ya sea de la misma arquitectura o de aplicaciones de terceros, escritos en diferentes lenguajes de programación (Ramírez Carvajal & Salazar Álvarez, 2019, p. 60).
*   Los componentes de la arquitectura son fáciles de escalar según sea necesario, lo que resulta en un sistema resiliente y tolerante a fallos (Ramírez Carvajal & Salazar Álvarez, 2019, p. 60).

El documento no presenta una sección explícita de "Recomendaciones".

### **14. Clasificación del Antecedente**
**Internacional.** El trabajo fue desarrollado en la Universidad Cooperativa de Colombia, en Bogotá, por lo que constituye un antecedente de carácter internacional para una tesis realizada en Perú.

### **15. Justificación Académica del Uso como Antecedente**
Este trabajo de grado es un antecedente de gran relevancia para una tesis en Ingeniería de Sistemas por las siguientes razones:

*   **Valor Metodológico y Práctico:** El documento funciona como una guía detallada y un tutorial práctico para la construcción de una arquitectura de microservicios desde cero. Describe paso a paso la configuración e implementación de cada componente del ecosistema Spring Cloud (Config, Eureka, Gateway, Hystrix), lo cual proporciona una hoja de ruta técnica clara y replicable para un proyecto de implementación.
*   **Valor Tecnológico:** Demuestra la aplicación de un stack tecnológico moderno, coherente y de alta demanda en la industria (Spring Boot, Spring Cloud, Vue.js, PostgreSQL). La integración de estos componentes para resolver problemas de configuración, descubrimiento de servicios, enrutamiento y tolerancia a fallos ofrece un modelo técnico robusto y actual que puede servir de base para el diseño de nuevas arquitecturas.
*   **Valor Contextual:** La propuesta se enfoca en el sector salud, un dominio complejo con altos requerimientos de disponibilidad, seguridad y escalabilidad. Este contexto, aunque no es universitario, comparte similitudes con los sistemas de información críticos de una universidad (como los sistemas de matrícula o bienestar universitario) que deben gestionar datos sensibles y soportar picos de carga. El análisis de cómo una arquitectura de microservicios resuelve estos problemas es directamente transferible.

### **16. Referencias**
Ramírez Carvajal, D. A., & Salazar Álvarez, J. D. (2019). *Propuesta de modelo de arquitectura distribuida en microservicios para la gestión de prestaciones de salud en la empresa Conexia sede Bogotá* [Tesis de pregrado, Universidad Cooperativa de Colombia]. Repositorio Institucional UCC. [https://repository.ucc.edu.co/entities/publication/e4861afb-f174-4e1a-96bf-9175afe1a5ff](https://repository.ucc.edu.co/entities/publication/e4861afb-f174-4e1a-96bf-9175afe1a5ff)