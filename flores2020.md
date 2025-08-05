# **Resumen Técnico del Trabajo de Grado: Arquitectura de Microservicios para la Federación Deportiva de Imbabura** {ignore=true}

## **Índice de Navegación** {ignore=true}

[TOC]

---

### **1. Título Completo**

ESTUDIO DE UNA ARQUITECTURA DE MICROSERVICIOS MEDIANTE SPRING CLOUD PARA EL DESARROLLO DEL MÓDULO DE REGISTRO Y SEGUIMIENTO MÉDICO DE LOS DEPORTISTAS EN LA FEDERACIÓN DEPORTIVA DE IMBABURA (Flores, 2020, p. 1).

### **2. Tipo de Documento**

Trabajo de Grado (Tesis de Pregrado) para la obtención del título de Ingeniero en Sistemas Computacionales (Flores, 2020, p. 1).

### **3. Autor**

Jeferson David Flores Landeta

### **4. Año de Publicación**

2020

### **5. Institución Académica**

Universidad Técnica del Norte (UTN), Facultad de Ingeniería en Ciencias Aplicadas, Carrera de Ingeniería en Sistemas Computacionales. Ibarra, Ecuador (Flores, 2020, p. 1).

### **6. Resumen Original**

"El presente documento de Trabajo de Grado: 'ESTUDIO DE UNA ARQUITECTURA DE MICROSERVICIOS MEDIANTE SPRING CLOUD PARA EL DESARROLLO DEL MÓDULO DE REGISTRO Y SEGUIMIENTO MÉDICO DE LOS DEPORTISTAS EN LA FEDERACIÓN DEPORTIVA DE IMBABURA', se encuentra conformado por 3 capítulos. En la parte de la Introducción se define el problema, objetivo general y objetivos específicos. De igual manera el alcance que va a tener el proyecto realizado, así como la justificación de la realización del mismo. En el capítulo 1, se realizó un marco teórico, con una breve reseña histórica de la Federación Deportiva de Imbabura, avances tecnológicos en el ámbito deportivo, antecedentes de la arquitectura de distribuida, herramientas utilizadas para el desarrollo de la aplicación web y estudio de la arquitectura Spring Cloud, todo lo relacionado a la ISO/IEC 25022 con sus características, subcaracterísticas y métricas correspondientes. En el capítulo 2, se detalla el desarrollo de la aplicación web para el módulo de registro y seguimiento médico de los deportistas en la Federación Deportiva de Imbabura. Esta aplicación se realizó utilizando Angular para el Front End, Spring Boot para el back End, JSON, PostgreSQL, todo esto se realizó mediante la Metodología Scrum hasta obtener las pruebas de aceptación del sistema desarrollado. En el capítulo 3, se estableció el modelo de calidad, detallando todo el proceso que se realizó para evaluar la aplicación web de acuerdo con los parámetros de la normativa ISO/IEC 25022. También, el estudio de una arquitectura de microservicios mediante Spring Cloud para integrar al proyecto de registro y seguimiento médico de los deportistas en la Federación Deportiva de Imbabura se validó con resultados cualitativos" (Flores, 2020, p. XV).

### **7. Objetivos**

#### **7.1. Objetivo General**

Estudiar una arquitectura de microservicios mediante Spring Cloud para el desarrollo del módulo de registro y seguimiento médico de los deportistas en la Federación Deportiva de Imbabura (Flores, 2020, p. XVIII).

#### **7.2. Objetivos Específicos**

- Estudiar y conceptualizar la arquitectura de microservicios mediante Spring Cloud (Flores, 2020, p. XVIII).
- Desarrollar un sistema aplicando la metodología Ágil SCRUM para el registro y seguimiento médico utilizando las herramientas Spring Boot (Back-End) y Angular4 (Front-End) (Flores, 2020, p. XIX).
- Evaluar los resultados obtenidos mediante métricas de eficiencia (Flores, 2020, p. XIX).

### **8. Pregunta de Investigación**

El documento plantea el problema a través de la siguiente pregunta explícita: "¿Existe un ineficiente proceso de registro y seguimiento médico de los deportistas en las áreas: de Psicología (Socio/Económico), Fisioterapia en la Federación Deportiva de Imbabura?" (Flores, 2020, p. XVIII).

### **9. Problemática Abordada**

La Federación Deportiva de Imbabura enfrenta un "ineficiente proceso de registro y seguimiento médico de los deportistas" en las áreas de Psicología y Fisioterapia. Este proceso se basa en el uso de "hojas de cálculos de Excel y papeles archivados", lo cual genera duplicidad e inconsistencia de información, demora en la atención y dificulta la consulta de las historias clínicas (Flores, 2020, pp. XVII-XVIII, XXII). La situación actual obliga a buscar una solución que automatice y optimice estos procesos.

### **10. Metodología Utilizada**

El proyecto empleó dos metodologías principales de forma combinada:

1.  **Metodología de Desarrollo Ágil SCRUM:** Se utilizó para gestionar todo el ciclo de vida del desarrollo de software. El trabajo documenta la aplicación de sus artefactos (Product Backlog, Sprint Backlog), roles (Product Owner, Scrum Master, Development Team) y eventos (Sprint Planning, Sprint Review, Retrospective). El desarrollo se organizó en cuatro Sprints (Sprint 0, 1, 2 y 3) de 40 horas cada uno (Flores, 2020, pp. 20, 33-34).

2.  **Norma ISO/IEC 25022 - Medición de la calidad en uso:** Se empleó para la validación y evaluación final del software desarrollado. Se definió un modelo de calidad enfocado en las características de **Eficiencia** y **Satisfacción**. La medición se realizó a través de un taller práctico con tareas específicas para evaluar el rendimiento y una encuesta de satisfacción basada en el **System Usability Scale (SUS)** (Flores, 2020, pp. 72, 75-78).

### **11. Tecnologías, Modelos y Marcos Aplicados**

| Categoría                        | Tecnología/Modelo/Marco        | Aplicación en el Proyecto                                                                                                                                                                                                                                                                                                                           |
| :------------------------------- | :----------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Arquitectura de Software**     | Arquitectura de Microservicios | Es el estilo arquitectónico central estudiado y aplicado para construir el sistema como un conjunto de servicios distribuidos (Flores, 2020, p. 3).                                                                                                                                                                                                 |
| **Framework Backend**            | Spring Boot                    | Utilizado como base para crear las aplicaciones Java y los microservicios, simplificando la configuración y el despliegue (Flores, 2020, p. 5).                                                                                                                                                                                                     |
| **Ecosistema de Microservicios** | Spring Cloud                   | Proporciona herramientas para implementar patrones de sistemas distribuidos como la configuración centralizada, el descubrimiento de servicios y la tolerancia a fallos (Flores, 2020, p. 4). Se implementaron **Spring Cloud Config**, **Spring Cloud Netflix** (Eureka para descubrimiento y Hystrix como Circuit Breaker) (Flores, 2020, p. 90). |
| **Framework Frontend**           | Angular 4                      | Se usó para desarrollar la interfaz de cliente (Front-End) como una Single Page Application (SPA), utilizando TypeScript (Flores, 2020, p. 13).                                                                                                                                                                                                     |
| **Base de Datos**                | PostgreSQL 9.6                 | Sistema de gestión de base de datos relacional para la persistencia de los datos (Flores, 2020, p. 16).                                                                                                                                                                                                                                             |
| **ORM / Persistencia**           | Java Persistence API (JPA)     | Utilizado como estándar para el mapeo objeto-relacional y la interacción con la base de datos desde la capa de negocio (Flores, 2020, p. 19).                                                                                                                                                                                                       |
| **Estándar de Calidad**          | ISO/IEC 25000 (SQuaRE)         | Marco general para la evaluación de la calidad del producto software. Específicamente, se usó la norma **ISO/IEC 25022** para medir la calidad en uso (Flores, 2020, pp. 22, 24).                                                                                                                                                                   |

### **12. Resultados Relevantes**

- **Desarrollo del Sistema:** Se completó el desarrollo del "módulo de registro y seguimiento médico de los deportistas", aplicando la metodología Scrum y entregando un producto funcional con las características definidas en las historias de usuario (Flores, 2020, p. 69).
- **Implementación de la Arquitectura:** Se validó cualitativamente la implementación de la arquitectura de microservicios. Se demostró el funcionamiento de **Spring Cloud Eureka** para el registro y descubrimiento de servicios y de **Spring Cloud Hystrix** para el monitoreo de las APIs invocadas, mostrando gráficas estadísticas sin porcentajes de error (Flores, 2020, pp. 90-92).
- **Evaluación de Calidad en Uso (Cuantitativo):** La evaluación final del sistema, basada en la norma ISO/IEC 25022, arrojó una calificación total de **80.86%** de calidad en uso, lo que corresponde a un puntaje de **8.09 sobre 10**. Este resultado se ubica en un nivel de "Rango Objetivo" con un grado de satisfacción "Satisfactorio" (Flores, 2020, pp. 88-89).
- **Resultados de Métricas Específicas:**
  - **Eficiencia:** La métrica de _Tiempo de Tareas_ obtuvo una calificación de 8.83/10 (excede los requisitos), mientras que la _Eficiencia del Tiempo_ obtuvo 8.72/10 (rango objetivo) (Flores, 2020, p. 88).
  - **Satisfacción:** Las métricas de _Utilidad_ (8.50/10), _Confianza_ (6.50/10) y _Comodidad_ (8.95/10) se ubicaron en el rango objetivo o lo excedieron, indicando una valoración general satisfactoria por parte de los usuarios (Flores, 2020, p. 88).

### **13. Conclusiones y Recomendaciones Clave**

**Conclusiones:**

- El marco teórico de arquitectura de microservicios con Spring Cloud sirvió como base fundamental para el desarrollo del sistema propuesto (Flores, 2020, p. 96).
- La aplicación de la metodología ágil SCRUM permitió gestionar el proyecto de software de manera ordenada, facilitando la interacción con el cliente y mejorando la eficiencia en los tiempos de desarrollo (Flores, 2020, p. 96).
- El uso de Spring Boot y Angular simplificó significativamente los procesos de configuración y desarrollo del sistema, respectivamente (Flores, 2020, p. 96).
- La matriz de calidad en uso de la norma ISO/IEC 25022 fue una herramienta eficaz para validar de manera ordenada el software, resultando en un valor de **80.86%** de calidad, lo que indica un grado de aceptación satisfactorio (Flores, 2020, p. 96).

**Recomendaciones:**

- Se recomienda implementar proyectos Spring Cloud para monitorear los microservicios y gestionar servicios REST con formato JSON (Flores, 2020, p. 97).
- Se aconseja utilizar la metodología SCRUM por su agilidad y estructura iterativa para el desarrollo de software (Flores, 2020, p. 97).
- Se recomienda utilizar la norma ISO/IEC 25022 para evaluar aplicaciones en uso, ya que garantiza la medición del buen funcionamiento y la satisfacción del usuario final (Flores, 2020, p. 97).

### **14. Clasificación del Antecedente**

**Internacional.** El trabajo de grado fue realizado en la Universidad Técnica del Norte en Ibarra, Ecuador. Para una tesis desarrollada en Perú, este documento constituye un antecedente internacional.

### **15. Justificación Académica del Uso como Antecedente**

Este documento es un antecedente de alto valor académico y técnico por tres razones fundamentales:

- **Valor Metodológico:** Proporciona un ejemplo práctico y riguroso de la aplicación combinada de la **metodología ágil SCRUM** para el desarrollo de un sistema y la norma **ISO/IEC 25022** para su evaluación cuantitativa. El uso de este estándar internacional de calidad ofrece un marco formal y replicable para medir la eficiencia y satisfacción del usuario, lo cual fortalece la validación de los resultados en cualquier tesis de ingeniería.
- **Valor Tecnológico:** Ofrece un estudio de caso detallado sobre la construcción de una arquitectura de microservicios desde cero utilizando un stack tecnológico moderno, específico y de código abierto: **Spring Cloud**, **Spring Boot** y **Angular**. La implementación de patrones como Service Discovery (Eureka) y Circuit Breaker (Hystrix) está claramente documentada, sirviendo como una guía técnica para proyectos que busquen implementar soluciones similares.
- **Valor Contextual:** La problemática abordada (automatización de procesos manuales basados en Excel y papel en una entidad pública como una federación deportiva) es análoga a los desafíos que enfrentan muchas instituciones universitarias en Latinoamérica, incluida la Universidad Nacional del Altiplano. El contexto de optimizar procesos administrativos en una organización con recursos limitados hace que las soluciones y conclusiones de este trabajo sean directamente relevantes y aplicables.

### **16. Referencias**

Flores Landeta, J. D. (2020). _Estudio de una arquitectura de microservicios mediante Spring Cloud para el desarrollo del módulo de registro y seguimiento médico de los deportistas en la Federación Deportiva de Imbabura_ [Tesis de pregrado, Universidad Técnica del Norte]. Repositorio Institucional de la Universidad Técnica del Norte. [https://repositorio.utn.edu.ec/handle/123456789/10445](https://repositorio.utn.edu.ec/handle/123456789/10445)
