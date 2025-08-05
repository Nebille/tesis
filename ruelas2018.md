# **Resumen Técnico de Artículo Científico: Modelo de Composición de Microservicios con Kubernetes**  {ignore=true}


## **Índice de Navegación**{ignore=true}

[TOC]

***

### **1. Título Completo**
MODELO DE COMPOSICIÓN DE MICROSERVICIOS PARA LA IMPLEMENTACIÓN DE UNA APLICACIÓN WEB DE COMERCIO ELECTRÓNICO UTILIZANDO KUBERNETES (Ruelas Acero, 2018, p. 728).

### **2. Tipo de Documento**
Artículo Original, publicado en una revista científica (Ruelas Acero, 2018, p. 728).

### **3. Autor**
Donia Alizandra Ruelas Acero.

### **4. Año de Publicación**
2018.

### **5. Institución Académica**
Universidad Nacional del Altiplano, Revista de Investigaciones de la Escuela de Posgrado (Ruelas Acero, 2018, p. 728).

### **6. Resumen Original**
"El comercio electrónico ha crecido en los últimos años y a consecuencia de ello ha recibido una mayor atención por de las empresas, las cuáles vienen invirtiendo en la implementación de aplicaciones web; incrementado su demanda y la existencia de usuarios concurrentes en determinados tiempos, ocasionando un mayor nivel de exigencia; que conlleva a problemas como la disponibilidad limitada, tiempo de respuesta excedida, y el rendimiento limitado al acceder a la aplicación web del comercio electrónico. Por otro lado la arquitectura de microservicios es una nueva tendencia que crece rápidamente en el mundo empresarial, sin embargo existe poca literatura de composición de microservicios. El objetivo de esta investigación ha sido proponer un modelo de composición de microservicios para la implementación de una aplicación Web de comercio electrónico utilizando la tecnología Kubernetes, para lo cual se utilizó el modelo y notación el proceso de negocio de comercio electrónico, el diseño arquitectónico de la composición de los microservicios, la implementación de los microservicios en forma independiente la evaluación de éstos se ha realizado a través de atributos de calidad, y la validación del modelo propuesto usando pruebas de carga. Como resultado se obtuvo que la aplicación web funciona con una mejora significativa en un 104 %, en los indicadores de rendimiento, disponibilidad y tiempo de respuesta, en comparación con una aplicación web basado en el modelo monolítico. Por lo que el modelo de composición de microservicios presentado tiene un funcionamiento significativo" (Ruelas Acero, 2018, p. 728).

### **7. Objetivo**
El objetivo de la investigación fue "proponer un modelo de composición de microservicios para la implementación de una aplicación web de comercio electrónico utilizando Kubernetes como tecnología de contenedores" (Ruelas Acero, 2018, p. 730).

### **8. Preguntas de Investigación e Hipótesis**
El documento no plantea explícitamente una pregunta de investigación o una hipótesis formal. Se enfoca en la propuesta y validación de un modelo para resolver una problemática identificada (Ruelas Acero, 2018, p. 728).

### **9. Problemática Abordada**
El crecimiento del comercio electrónico ha incrementado la demanda y la concurrencia de usuarios en las aplicaciones web, lo que ha generado problemas técnicos significativos en las implementaciones basadas en arquitecturas tradicionales (monolíticas). La problemática central abordada incluye:
*   **Disponibilidad limitada.**
*   **Tiempos de respuesta excedidos.**
*   **Rendimiento limitado** al acceder a las aplicaciones de comercio electrónico.

Adicionalmente, se identifica una "limitada literatura de composición de microservicios", lo que justifica la necesidad de proponer y validar un modelo formal para abordar este desafío (Ruelas Acero, 2018, p. 728).

### **10. Metodología Utilizada**
La metodología empleada en la investigación se puede desglosar en los siguientes componentes:

*   **Tipo de Investigación:** Se define como de tipo **experimental tecnológico**, ya que "manipula directamente la variable independiente, el modelo de composición de microservicios; para medir los efectos en la variable dependiente, el funcionamiento de la aplicación web de comercio electrónico" (Ruelas Acero, 2018, p. 730).
*   **Metodología de Desarrollo de Software:** Para el desarrollo de la aplicación web se utilizó la metodología **eXtreme Programming (XP)**, descrita como una "metodología ágil centrada en la programación de la solución software" (Ruelas Acero, 2018, p. 730).
*   **Recopilación de Requerimientos:** Se emplearon técnicas de **historias de usuario y tareas de ingeniería** para la captura de requerimientos (Ruelas Acero, 2018, p. 730).
*   **Validación del Modelo:** La validación se realizó mediante **pruebas de carga**, utilizando la herramienta tecnológica **Locust** para simular 500 usuarios concurrentes con una tasa de eclosión de 10 usuarios por segundo, generando 20 peticiones por segundo para medir los indicadores de rendimiento, disponibilidad y tiempo de respuesta (Ruelas Acero, 2018, pp. 730, 732).

### **11. Tecnologías, Modelos y Marcos Aplicados**

| Categoría | Tecnología/Modelo/Marco | Aplicación en el Proyecto |
| :--- | :--- | :--- |
| **Arquitectura de Software** | Arquitectura de Microservicios | Es el estilo arquitectónico central de la propuesta, implementado para mejorar la escalabilidad y el rendimiento (Ruelas Acero, 2018, p. 729). |
| **Orquestación de Contenedores** | Kubernetes | Tecnología de infraestructura principal utilizada para la gestión y despliegue de los microservicios en contenedores (Ruelas Acero, 2018, p. 728). |
| **Contenedores** | Docker | Se menciona como la tecnología de contenedores que, junto a Kubernetes, ayuda en el aprovechamiento de la arquitectura de microservicios (Ruelas Acero, 2018, p. 730). |
| **Modelo de Composición** | Álgebra de Composición de Servicios | Se utiliza un modelo algebraico basado en la notación de Hamadi y Benatallah (2003) para definir formalmente la interacción entre los microservicios (paralela, alternativa, secuencial) (Ruelas Acero, 2018, p. 731). |
| **Gateway y Enrutamiento** | API Gateway con NGINX | La arquitectura física del modelo incluye un API Gateway que utiliza el servidor proxy NGINX, encargado del descubrimiento de los microservicios (Ruelas Acero, 2018, p. 732). |
| **Protocolo de Comunicación** | REST (Representational State Transfer) | Las APIs de los microservicios fueron expuestas como puntos finales de tipo REST (Ruelas Acero, 2018, p. 732). |
| **Herramienta de Pruebas** | Locust | Herramienta tecnológica utilizada para simular las pruebas de carga y obtener los datos cuantitativos de rendimiento (Ruelas Acero, 2018, p. 732). |
| **Metodología de Desarrollo** | eXtreme Programming (XP) | Metodología ágil empleada para el desarrollo de la aplicación web (Ruelas Acero, 2018, p. 730). |

### **12. Resultados Relevantes**
La investigación presenta una comparación cuantitativa entre el modelo propuesto (basado en microservicios) y un modelo monolítico de referencia, con los siguientes resultados clave:

*   **Mejora General del Funcionamiento:** La aplicación web desarrollada con el modelo de composición de microservicios "funciona con una mejora significativa en un **104 %**" en los indicadores de rendimiento, disponibilidad y tiempo de respuesta, en comparación con la aplicación monolítica (Ruelas Acero, 2018, p. 728).
*   **Tiempo de Respuesta:** El modelo propuesto logró una mejora del **75%** en el tiempo de respuesta cuando se alcanzó una carga de 20 peticiones por segundo. Específicamente, el modelo monolítico tuvo un tiempo de 3021 ms, mientras que el modelo de microservicios respondió en 750 ms (Ruelas Acero, 2018, p. 733).
*   **Disponibilidad:** Se observó una mejora del **44%** en la disponibilidad. A 20 peticiones por segundo, la disponibilidad del modelo monolítico cayó al 37%, mientras que la del modelo de microservicios se mantuvo en un 81% (Ruelas Acero, 2018, p. 734).
*   **Rendimiento:** El modelo de microservicios mostró una mejora del **194%** en el rendimiento (medido en peticiones por minuto) a una carga de 20 peticiones por segundo, procesando 740 peticiones frente a las 252 del modelo monolítico (Ruelas Acero, 2018, p. 735).

### **13. Conclusiones y Recomendaciones Clave**
**Conclusiones:**
*   La implementación de la aplicación web de comercio electrónico basada en el modelo de composición de microservicios "funciona significativamente, en comparación con una aplicación web basado en el modelo monolítico, en un 104% con respecto a los indicadores de rendimiento, disponibilidad y tiempo de respuesta" (Ruelas Acero, 2018, p. 736).
*   La arquitectura de microservicios permitió la separación de funcionalidades del proceso de negocio en partes más pequeñas y manejables, enfocadas en funcionalidades específicas e implementadas de forma independiente (Ruelas Acero, 2018, p. 736).
*   A nivel de infraestructura, el uso de tecnologías de contenedores como Docker y su gestión con Kubernetes fue fundamental para el éxito de la implementación, diferenciándose del soporte requerido por una arquitectura monolítica (Ruelas Acero, 2018, p. 736).

El documento no presenta una sección explícita de "Recomendaciones".

### **14. Clasificación del Antecedente**
**Nacional.** El artículo fue publicado en la Revista de Investigaciones de la Escuela de Posgrado de la Universidad Nacional del Altiplano, Puno, Perú. Por lo tanto, constituye un antecedente de carácter nacional.

### **15. Justificación Académica del Uso como Antecedente**
Este artículo científico es un antecedente de alto valor para una tesis en Ingeniería de Sistemas por las siguientes razones:

*   **Valor Metodológico:** Aplica un **diseño experimental cuantitativo** para validar un modelo de software. El uso de **pruebas de carga** con una herramienta específica (Locust) para medir y comparar indicadores clave de rendimiento (tiempo de respuesta, disponibilidad, peticiones/minuto) entre una arquitectura monolítica y una de microservicios, proporciona un marco metodológico riguroso y replicable para evaluar el impacto de una propuesta arquitectónica.
*   **Valor Tecnológico:** Demuestra la implementación práctica de una arquitectura de microservicios utilizando **Kubernetes** como orquestador de contenedores. Este enfoque es altamente relevante y actual en la industria del software. El documento detalla la composición de los microservicios y su arquitectura física, sirviendo como un caso de estudio técnico concreto.
*   **Valor Contextual:** La investigación se desarrolla en el contexto peruano (publicada por la Universidad Nacional del Altiplano) y aborda un problema común en el desarrollo de software en el país: la migración de sistemas monolíticos a arquitecturas más modernas y escalables para soportar el crecimiento del negocio (en este caso, comercio electrónico). Esto le confiere una gran relevancia para proyectos de tesis que busquen abordar problemáticas similares en el entorno nacional.

### **16. Referencias**
Ruelas Acero, D. A. (2018). Modelo de composición de microservicios para la implementación de una aplicación web de comercio electrónico utilizando kubernetes. *Revista de Investigaciones de la Escuela de Posgrado*, *7*(3), 728-737. doi: [https://doi.org/10.26788/riepg.v7i3.371](https://doi.org/10.26788/riepg.v7i3.371)