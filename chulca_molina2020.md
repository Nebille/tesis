
# **Resumen Técnico del Trabajo de Titulación: Migración a Microservicios del Sistema SISLAB** {ignore=true}

## **Índice de Navegación** {ignore=true}

[TOC]

***

### **1. Título Completo**
MIGRACIÓN HACIA UNA ARQUITECTURA BASADA EN MICROSERVICIOS DEL SISTEMA DE GESTIÓN CENTRALIZADA DE LABORATORIOS DE LA DGIP (Chulca & Molina, 2020, p. 1).

### **2. Tipo de Documento**
Trabajo de Titulación (Tesis de Pregrado) para la obtención del Título de Ingeniero en Sistemas Informáticos y de Computación (Chulca & Molina, 2020, p. 1).

### **3. Autores**
*   Chulca Quilachamín, Cristhian Andres
*   Molina Lopez, Raúl Patricio

### **4. Año de Publicación**
2020

### **5. Institución Académica**
Escuela Politécnica Nacional (EPN) - Facultad de Ingeniería de Sistemas. Quito, Ecuador.

### **6. Resumen Original**
"A lo largo del ciclo de vida del software y en casi todas las metodologías se contempla una etapa de diseño de arquitectura de software, la misma que en poca o gran medida ha sido muchas veces solapada por la etapa de implementación del software. Producto de este solapamiento se han creado e implementado arquitecturas monolíticas incapaces de crecer, emergiendo de esta manera la necesidad de migrar a otra arquitectura que le otorgue al sistema la capacidad de flexibilidad, modificabilidad y comprensibilidad del software; beneficios de los que carecen las arquitecturas monolíticas. Una de las arquitecturas que se caracteriza por su escalabilidad es la arquitectura de Microservicios. El buen diseño de una arquitectura de microservicios, representa un conjunto de servicios que son desplegables de forma independiente y que ofrece un alto grado de resiliencia y escalabilidad para la aplicación. Sin embargo, el proceso de transformar una arquitectura a otra requiere una gran inversión en un plan de ejecución para lograr una migración exitosa, este reto es abordado para el presente trabajo de titulación donde se plantea la implementación de una arquitectura de microservicios basado en una propuesta metodológica de migración de arquitecturas monolíticas hacia microservicios. La implementación aquí presentada contempla el estudio de herramientas disponibles para el desarrollo de microservicios, la selección de la metodología de desarrollo ágil, la adquisición de conocimiento previo de la funcionalidad de la aplicación a migrar, para luego llevar a cabo un completo análisis del código fuente y finalmente aplicar un trabajo de ingeniería inversa sobre la base de datos para comprender los procesos de negocio de la aplicación. La implementación de la migración presentada en este trabajo de titulación se ha llevado a cabo sobre el Sistema de Gestión Centralizada de Laboratorios (SISLAB), perteneciente al Sistema Integrado de Información (SII) de la Escuela Politécnica Nacional del Ecuador" (Chulca & Molina, 2020, p. xiv).

### **7. Objetivos**

#### **7.1. Objetivo General**
Implementar una arquitectura de microservicios para el Sistema de Gestión Centralizada de Laboratorios (SISLAB), basándose en una propuesta metodológica de migración de arquitecturas monolíticas, con el fin de solventar problemas de escalabilidad, mantenibilidad y resiliencia (Chulca & Molina, 2020, pp. 1, xiv).

#### **7.2. Objetivos Específicos**
Aunque no están listados explícitamente, se infieren de la metodología y el resumen los siguientes objetivos específicos:
*   Estudiar las herramientas y tecnologías disponibles para el desarrollo de una arquitectura de microservicios.
*   Analizar la funcionalidad, código fuente y base de datos del sistema monolítico existente (SISLAB) para comprender su lógica de negocio.
*   Descomponer el sistema monolítico en un conjunto de microservicios funcionales independientes.
*   Diseñar e implementar la nueva arquitectura basada en microservicios utilizando una metodología de desarrollo ágil (Scrum).
*   Validar la arquitectura resultante mediante pruebas de estrés y un checklist de la industria para verificar la estabilidad, confiabilidad y rendimiento.

### **8. Preguntas de Investigación**
El documento no formula una hipótesis o preguntas de investigación de manera explícita. Es un proyecto de desarrollo e implementación tecnológica enfocado en aplicar una solución de ingeniería (migración a microservicios) a un problema concreto (limitaciones de un sistema monolítico), siguiendo una metodología preestablecida.

### **9. Problemática Abordada**
El Sistema de Gestión Centralizada de Laboratorios (SISLAB) de la Escuela Politécnica Nacional presenta varios problemas derivados de su naturaleza monolítica y su tecnología tradicional (desarrollada en 2009). Los problemas clave son:
*   **Falta de Escalabilidad y Mantenibilidad:** El sistema ha experimentado un crecimiento continuo, añadiendo nuevas funcionalidades que, debido a la arquitectura monolítica, dificultan su escalamiento y mantenimiento (Chulca & Molina, 2020, p. 1).
*   **Baja Flexibilidad y Modificabilidad:** La estructura monolítica impide extraer únicamente los servicios requeridos por nuevas entidades, limitando la capacidad de adaptación del sistema (Chulca & Molina, 2020, p. 26).
*   **Alta Demanda de Estabilidad y Resiliencia:** Al ser un sistema central para la gestión de laboratorios, requiere alta disponibilidad, pero su arquitectura monolítica es propensa a fallos que afectan a todo el sistema (Chulca & Molina, 2020, pp. 1, 26).

### **10. Metodología Utilizada**
La investigación se basa en una combinación de una metodología de migración y una metodología de desarrollo ágil:

1.  **Metodología de Migración:** Se adopta la "Propuesta Metodológica para Migración de Sistemas Web con Arquitectura Monolítica hacia una Arquitectura Basada en Microservicios" de Arboleda (2018). Esta propuesta se estructura en cuatro etapas principales (Chulca & Molina, 2020, p. 20):
    *   **Etapa 1: Comprensión:** Análisis del sistema monolítico actual (SISLAB), incluyendo su estructura, módulos, metodología de desarrollo original (RUP) y base de datos.
    *   **Etapa 2: Descomposición:** Se elige la técnica de **descomposición por funcionalidad** para dividir el monolito en microservicios, resultando en 3 microservicios principales (el cuarto, de facturación, ya estaba separado).
    *   **Etapa 3: Asociación:** Diseño y acoplamiento de los componentes del ecosistema de microservicios (plataforma de aplicación, comunicación, etc.).
    *   **Etapa 4: Validación:** Evaluación de la nueva arquitectura utilizando el checklist de **"Production Ready Microservices" de Susan Fowler**.

2.  **Metodología de Desarrollo:** Se utilizó **Scrum** como marco de trabajo ágil para gestionar el proyecto. El documento detalla la planificación y ejecución de 12 Sprints, incluyendo la definición del Product Backlog, roles (Product Owner, Scrum Master, Team), reuniones de planificación, retrospectivas y gráficos burndown para el seguimiento del progreso (Chulca & Molina, 2020, pp. 47-90).

### **11. Tecnologías, Modelos y Marcos Aplicados**

| Categoría | Tecnología/Modelo/Marco | Descripción |
| :--- | :--- | :--- |
| **Arquitectura de Software** | Arquitectura de Microservicios | Modelo final implementado para lograr escalabilidad y despliegue independiente (Chulca & Molina, 2020, p. 2). |
| | Arquitectura Monolítica | Arquitectura original del sistema SISLAB, objeto de la migración (Chulca & Molina, 2020, p. 5). |
| **Backend** | Java, Spring Framework, Spring Boot | Utilizados para el desarrollo de los microservicios y la lógica de negocio (Chulca & Molina, 2020, p. 45). |
| | Spring Data JPA / Hibernate | Para la persistencia y comunicación con la base de datos (Chulca & Molina, 2020, p. 45). |
| **Frontend** | Angular (v7), TypeScript | Framework para construir la Single Page Application (SPA) (Chulca & Molina, 2020, p. 45). |
| | Angular Material | Librería de componentes UI para la interfaz de usuario. |
| **Base de Datos** | PostgreSQL | Sistema de gestión de base de datos relacional existente que se mantuvo (Chulca & Molina, 2020, p. 43). |
| **Ecosistema de Microservicios** | Spring Cloud: API Gateway (Zuul) | Punto de entrada único para todas las peticiones de los clientes, gestionando el enrutamiento dinámico (Chulca & Molina, 2020, p. 92). |
| | Spring Cloud: Service Discovery (Eureka) | Permite el registro y descubrimiento de las instancias de microservicios (Chulca & Molina, 2020, p. 95). |
| | Spring Cloud: Load Balancer (Ribbon) | Librería para balanceo de carga de peticiones entre las instancias de los servicios (Chulca & Molina, 2020, p. 95). |
| **Seguridad** | JSON Web Tokens (JWT) | Utilizados para asegurar la comunicación entre el frontend y el backend (Chulca & Molina, 2020, p. 45). |
| **Herramientas de Desarrollo** | Spring Tool Suite 4 (Eclipse), Visual Studio Code | IDEs para el desarrollo de backend y frontend, respectivamente (Chulca & Molina, 2020, pp. 45-46). |

### **12. Resultados Relevantes**
*   **Migración Exitosa:** Se logró migrar la funcionalidad del sistema monolítico SISLAB a una arquitectura de tres microservicios principales, con un cuarto microservicio simulado para facturación, desplegados en un entorno de desarrollo (Chulca & Molina, 2020, p. 109).
*   **Diseño Arquitectónico Final:** Se implementó una arquitectura final compuesta por un frontend SPA en Angular que consume una API REST expuesta por un API Gateway (Zuul). El ecosistema de microservicios (desarrollados en Spring Boot) se gestiona a través de un servidor de descubrimiento (Eureka) y un balanceador de carga (Ribbon) (Chulca & Molina, 2020, pp. 91-92).
*   **Pruebas de Estrés Cuantitativas:** Se realizaron pruebas de estrés para cada microservicio, demostrando su rendimiento bajo carga. Por ejemplo, para el Microservicio 1, con 2000 peticiones, se obtuvo un tiempo de respuesta promedio de 31 ms (Chulca & Molina, 2020, pp. 100-102). Para el Microservicio 2, el promedio fue de 34 ms (Chulca & Molina, 2020, p. 104). Estos resultados proporcionan una línea base cuantitativa del rendimiento del nuevo sistema.
*   **Validación Funcional y No Funcional:** Se validó la nueva arquitectura con una parte del checklist de Susan Fowler, confirmando que cumple con prácticas clave para sistemas en fase de pruebas, como el uso de repositorios de código centralizados (Git), el manejo de dependencias y la observabilidad básica a través de logs (Chulca & Molina, 2020, pp. 106-108).
*   **Documentación del Proceso Ágil:** La tesis documenta de forma exhaustiva el proceso de desarrollo a través de 12 Sprints, incluyendo la planificación detallada, las tareas asignadas y los gráficos burndown que muestran el progreso y los desafíos del equipo (Chulca & Molina, 2020, pp. 70-77).

### **13. Conclusiones y Recomendaciones Clave**
**Conclusiones:**
*   La colaboración con un experto funcional del sistema a migrar es indispensable debido a la alta probabilidad de que existan cambios y funcionalidades no documentadas en sistemas legados (Chulca & Molina, 2020, p. 109).
*   La metodología de migración propuesta debería incorporar formalmente una etapa de comprensión de procesos de negocio utilizando herramientas como diagramas UML, para reducir la incertidumbre durante el desarrollo (Chulca & Molina, 2020, p. 109).
*   La funcionalidad de los microservicios desarrollados fue probada exitosamente en un ambiente de desarrollo, replicando los procesos de negocio del monolito de manera incremental y paralela (Chulca & Molina, 2020, p. 109).

**Recomendaciones:**
*   La aplicación de Scrum como marco ágil es altamente beneficiosa en proyectos de migración, ya que permite flexibilidad para realizar cambios tecnológicos significativos durante el proyecto (como el cambio del stack de Red Hat a Spring) (Chulca & Molina, 2020, p. 110).
*   Se recomienda realizar un estudio previo exhaustivo de las herramientas y tecnologías disponibles antes de iniciar la implementación, especialmente para arquitecturas relativamente nuevas como los microservicios (Chulca & Molina, 2020, p. 110).
*   En futuras propuestas de migración, se sugiere implementar al menos un microservicio funcional desde el inicio para obtener estadísticas tempranas de rendimiento y detectar posibles problemas de manera proactiva (Chulca & Molina, 2020, p. 110).

### **14. Clasificación del Antecedente**
**Internacional.** El trabajo fue desarrollado en la Escuela Politécnica Nacional en Quito, Ecuador, por lo que constituye un antecedente internacional para una investigación realizada en Perú.

### **15. Justificación Académica del Uso como Antecedente**
Este trabajo de titulación es un antecedente de alto valor por las siguientes razones:
*   **Valor Metodológico:** Proporciona un caso de estudio real y detallado sobre la aplicación de una **metodología estructurada de cuatro fases (Comprensión, Descomposición, Asociación, Validación)** para la migración de un sistema monolítico a microservicios. Adicionalmente, documenta la implementación práctica de **Scrum** en un proyecto de esta naturaleza, detallando la planificación y ejecución de 12 Sprints, lo cual sirve como guía procedimental para proyectos similares.
*   **Valor Contextual:** Aborda la migración de un sistema de gestión universitario (SISLAB) en una institución pública de educación superior en Latinoamérica (EPN, Ecuador). Este contexto es directamente análogo al de la Universidad Nacional del Altiplano, donde sistemas legados con problemáticas similares de escalabilidad y mantenibilidad son comunes. La naturaleza regional del antecedente lo hace más relevante que ejemplos de contextos empresariales o de otras regiones del mundo.
*   **Valor Tecnológico:** Documenta la selección, implementación y validación de un **stack tecnológico moderno y de código abierto (Spring Boot, Angular, Spring Cloud)**, justificando el cambio desde una plataforma propietaria (Red Hat). Ofrece soluciones prácticas a desafíos técnicos específicos, como la generación de claves primarias no numéricas en JPA y la orquestación de un ecosistema de microservicios. Los resultados de las **pruebas de estrés y la validación con el checklist de Susan Fowler** proveen un marco técnico riguroso para la evaluación de resultados.

### **16. Referencias**
Chulca, C. A., & Molina, R. P. (2020). *Migración hacia una arquitectura basada en microservicios del sistema de gestión centralizada de laboratorios de la DGIP* [Tesis de pregrado, Escuela Politécnica Nacional]. Repositorio Digital de la Escuela Politécnica Nacional. [http://bibdigital.epn.edu.ec/handle/15000/20834](http://bibdigital.epn.edu.ec/handle/15000/20834)