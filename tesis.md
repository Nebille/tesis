# **UNIVERSIDAD NACIONAL DEL ALTIPLANO - PUNO**

## **FACULTAD DE INGENIERÍA MECÁNICA ELÉCTRICA, ELECTRÓNICA Y SISTEMAS**

### **ESCUELA PROFESIONAL DE INGENIERÍA DE SISTEMAS**

<div align="center">
![Logo de la Universidad Nacional del Altiplano](media/logo-unap.png)
</div>

## **MODELO BASADO EN ARQUITECTURA DE MICROSERVICIOS PARA LA IMPLEMENTACIÓN DE UNA APLICACIÓN WEB EN LA EMPRESA NACIONAL DE LA COCA S.A. UTILIZANDO SPRING CLOUD**

### **TESIS**

#### **PRESENTADA POR:**

**Bach. QUISPE HANCCO EDSON JOEL**

#### **PARA OPTAR EL TÍTULO PROFESIONAL DE:**

**INGENIERO DE SISTEMAS**

**LÍNEA DE INVESTIGACIÓN:** Ingeniería de Software, Bases de Datos e Inteligencia de Negocios

**PUNO – PERÚ**

**2025**

<div style="page-break-after: always;"></div>

## **DEDICATORIA**

<a id="dedicatoria"></a>

A mis padres, quienes con su amor incondicional, sacrificio y ejemplo de perseverancia han sido el pilar fundamental en mi formación académica y personal.

A mis hermanos, por ser fuente constante de motivación y alegría, recordándome siempre la importancia de la familia.

A mis docentes de la Escuela Profesional de Ingeniería de Sistemas, por compartir sus conocimientos y experiencias que han fortalecido mi desarrollo profesional y humano.

A la Universidad Nacional del Altiplano, mi alma máter, por brindarme las herramientas necesarias para contribuir al desarrollo tecnológico de nuestra región y país.

<div style="page-break-after: always;"></div>

## **AGRADECIMIENTOS**

<a id="agradecimientos"></a>

Mi profundo agradecimiento a:

**Dios**, por darme la fortaleza, sabiduría y perseverancia necesarias para culminar esta etapa de mi formación profesional.

La **Universidad Nacional del Altiplano - Puno**, por brindarme una formación integral de calidad y las oportunidades para desarrollarme como profesional.

Mi asesora de tesis, **D.Sc. Donia Alizandra Ruelas Acero**, por su invaluable orientación académica, paciencia y dedicación durante todo el proceso de investigación. Su experiencia y conocimientos fueron fundamentales para el desarrollo exitoso de este trabajo.

Los miembros del jurado evaluador: **Dr. Henry Ivan Condori Alejo**, **M.Sc. Marga Isabel Ingaluque Arapa** y **D.Sc. Adolfo Carlos Jimenez Chura**, por sus valiosas observaciones, sugerencias y tiempo dedicado a enriquecer la calidad de esta investigación.

La **Empresa Nacional de la Coca S.A. ([ENACO S.A.](#acronimo-enaco))**, especialmente a la Agencia Juliaca, por permitirme desarrollar esta investigación en sus instalaciones y brindarme acceso a la información técnica necesaria para la realización de este estudio.

El personal técnico y administrativo de ENACO S.A., por su colaboración y apoyo durante la fase de implementación y pruebas del sistema.

Mis compañeros de estudio y amigos, por compartir conocimientos, experiencias y momentos de apoyo mutuo durante nuestra formación universitaria.

A todas las personas que, de una u otra manera, contribuyeron a la realización exitosa de este trabajo de investigación.

<div style="page-break-after: always;"></div>

## **ÍNDICE GENERAL**

<a id="indice-general"></a>

**[DEDICATORIA](#dedicatoria)**<br>
**[AGRADECIMIENTOS](#agradecimientos)**<br>
**[ÍNDICE DE FIGURAS](#índice-de-figuras)**<br>
**[ÍNDICE DE TABLAS](#índice-de-tablas)**<br>
**[LISTA DE ACRÓNIMOS](#lista-de-acrónimos)**<br>
**[RESUMEN](#resumen)**<br>
**[ABSTRACT](#abstract)**

[**I. INTRODUCCIÓN**](#i-introducción)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.1. Descripción de la Realidad del Problema](#1-1-descripción-de-la-realidad-del-problema)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.2. Formulación del Problema](#1-2-formulación-del-problema)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.2.1. Problema General](#1-2-1-problema-general)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.2.2. Problemas Específicos](#1-2-2-problemas-específicos)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.3. Objetivos de la Investigación](#1-3-objetivos-de-la-investigación)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.3.1. Objetivo General](#1-3-1-objetivo-general)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.3.2. Objetivos Específicos](#1-3-2-objetivos-específicos)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.4. Hipótesis de la Investigación](#1-4-hipótesis-de-la-investigación)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.4.1. Hipótesis General](#1-4-1-hipótesis-general)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.4.2. Hipótesis Específicas](#1-4-2-hipótesis-específicas)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[1.5. Justificación](#1-5-justificación)<br>

[**II. REVISIÓN DE LITERATURA**](#ii-revisión-de-literatura)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[2.1. Marco Teórico](#2-1-marco-teórico)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.1. Arquitectura de Aplicaciones Web](#2-1-1-arquitectura-de-aplicaciones-web)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.2. Arquitectura Monolítica](#2-1-2-arquitectura-monolítica)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.3. Arquitectura de Microservicios](#2-1-3-arquitectura-de-microservicios)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.4. Aplicación de Página Única (SPA)](#2-1-4-aplicación-de-página-única-spa)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.5. Aplicación Web Progresiva (PWA)](#2-1-5-aplicación-web-progresiva-pwa)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.6. API, REST y RESTful](#2-1-6-api-rest-y-restful)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1.7. Pruebas de Carga y Estrés: Fundamentos Teóricos](#2-1-7-pruebas-de-carga-y-estrés-fundamentos-teóricos)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[2.2. Antecedentes de la Investigación](#2-2-antecedentes-de-la-investigación)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.1. Antecedentes Internacionales](#2-2-1-antecedentes-internacionales)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.2. Antecedentes Nacionales](#2-2-2-antecedentes-nacionales)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.3. Antecedentes Regionales](#2-2-3-antecedentes-regionales)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2.4. Síntesis y Relevancia de Antecedentes](#2-2-4-síntesis-y-relevancia-de-antecedentes)<br>

[**III. MATERIALES Y MÉTODOS**](#iii-materiales-y-métodos)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[3.1. Lugar de Estudio](#3-1-lugar-de-estudio)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[3.2. Población](#3-2-población)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[3.3. Muestra](#3-3-muestra)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[3.4. Método y Diseño de Investigación](#3-4-método-y-diseño-de-investigación)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[3.5. Técnicas y Herramientas Metodológicas](#3-5-técnicas-y-herramientas-metodológicas)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.5.1. Metodología de Desarrollo Ágil](#3-5-1-metodología-de-desarrollo-ágil)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.5.2. Pruebas de Carga y Estrés Aplicadas](#3-5-2-pruebas-de-carga-y-estrés-aplicadas)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[3.6. Stack Tecnológico Empleado](#3-6-stack-tecnológico-empleado)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.6.1. Descubrimiento de Servicios: Eureka](#3-6-1-descubrimiento-de-servicios-eureka)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.6.2. Gestión de Proyectos: Apache Maven](#3-6-2-gestión-de-proyectos-apache-maven)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.6.3. Pruebas de Rendimiento: Apache JMeter](#3-6-3-pruebas-de-rendimiento-apache-jmeter)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.6.4. Lenguaje Backend: Java](#3-6-4-lenguaje-backend-java)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.6.5. Frameworks Backend: Spring Boot y Spring Cloud](#3-6-5-frameworks-backend-spring-boot-y-spring-cloud)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.6.6. Framework Frontend: Angular](#3-6-6-framework-frontend-angular)<br>

[**IV. RESULTADOS Y DISCUSIÓN**](#iv-resultados-y-discusión)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[4.1. Resultados](#4-1-resultados)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.1.1. Identificación y Análisis de Requerimientos (O.E. 1)](#4-1-1-identificación-y-análisis-de-requerimientos-oe-1)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.1.2. Diseño Arquitectónico del Modelo de Microservicios (O.E. 2)](#4-1-2-diseño-arquitectónico-del-modelo-de-microservicios-oe-2)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.1.3. Implementación del Prototipo con Microservicios (O.E. 3)](#4-1-3-implementación-del-prototipo-con-microservicios-oe-3)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.1.4. Implementación del Prototipo Monolítico de Referencia (O.E. 4)](#4-1-4-implementación-del-prototipo-monolítico-de-referencia-oe-4)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.1.5. Evaluación Comparativa de Indicadores Clave (O.E. 5)](#4-1-5-evaluación-comparativa-de-indicadores-clave-oe-5)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[4.2. Discusión de Resultados](#4-2-discusión-de-resultados)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.1. Análisis del Rendimiento y Tiempo de Respuesta](#4-2-1-análisis-del-rendimiento-y-tiempo-de-respuesta)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.2. Análisis de la Disponibilidad y Resiliencia](#4-2-2-análisis-de-la-disponibilidad-y-resiliencia)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.2.3. Implicaciones del Diseño y la Metodología](#4-2-3-implicaciones-del-diseño-y-la-metodología)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[4.3. Prueba de Hipótesis](#4-3-prueba-de-hipótesis)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1. Prueba de Hipótesis para el Tiempo de Respuesta](#4-3-1-prueba-de-hipótesis-para-el-tiempo-de-respuesta)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.2. Prueba de Hipótesis para la Disponibilidad](#4-3-2-prueba-de-hipótesis-para-la-disponibilidad)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.3. Prueba de Hipótesis para el Rendimiento](#4-3-3-prueba-de-hipótesis-para-el-rendimiento)<br>

[**V. CONCLUSIONES**](#v-conclusiones)<br>
[**VI. RECOMENDACIONES**](#vi-recomendaciones)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[6.1. Recomendaciones Estratégicas para ENACO S.A.](#6-1-recomendaciones-estratégicas-para-enaco-sa)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[6.2. Recomendaciones Técnicas Específicas](#6-2-recomendaciones-técnicas-específicas)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[6.3. Recomendaciones para Futuras Investigaciones](#6-3-recomendaciones-para-futuras-investigaciones)<br>
[**VII. REFERENCIAS**](#referencias)<br>
[**ANEXOS**](#anexos)

<div style="page-break-after: always;"></div>

## **ÍNDICE DE FIGURAS**

<a id="índice-de-figuras"></a>

[**Figura 1.** Arquitectura multirregión de alta disponibilidad desplegada por Netflix](#fig1-arq-netflix-eureka)<br>
[**Figura 2.** Diagrama entidad-relación de los procesos comerciales de Enaco S.A.](#fig2-diag-er-procesos-comerciales)<br>
[**Figura 3.** Diagrama de casos de uso de los procesos comerciales de Enaco S.A.](#fig3-casos-uso-procesos-comerciales)<br>
[**Figura 4.** Arquitectura de microservicios propuesta para la aplicación web de Enaco S.A.](#fig4-arq-microservicios-propuesta)<br>
[**Figura 5.** Arquitectura de la Aplicación de Página Única (SPA)](#fig5-arq-spa)<br>
[**Figura 6.** Arquitectura de la Aplicación Web Progresiva (PWA)](#fig6-arq-pwa)<br>
[**Figura 7.** Compilación de la Aplicación Web Progresiva (PWA)](#fig7-compilacion-pwa)<br>
[**Figura 8.** Archivos compilados de la Aplicación de Página Única (SPA)](#fig8-archivos-spa)<br>
[**Figura 9.** Esquema de intercepción y enrutamiento del DataSource en el microservicio ENACO](#fig9-datasource-routing)<br>
[**Figura 10.** Arquitectura monolítica de referencia para los procesos comerciales de Enaco S.A.](#fig10-arq-monolitica-referencia)<br>
[**Figura 11.** Comparativa de tiempo de respuesta: Microservicios vs. Monolítico](#fig11-comp-tiempo-respuesta)<br>
[**Figura 12.** Comparativa de disponibilidad: Microservicios vs. Monolítico](#fig12-comp-disponibilidad)<br>
[**Figura 13.** Comparativa de rendimiento (throughput): Microservicios vs. Monolítico](#fig13-comp-rendimiento)<br>
[**Figura A.1.** Diagrama entidad-relación del módulo de Mantenimiento General (MGE)](#fig-a1-diag-er-mge)<br>
[**Figura A.2.** Diagrama entidad-relación del subsistema de Compras (CMP)](#fig-a2-diag-er-cmp)<br>
[**Figura A.3.** Diagrama entidad-relación del subsistema de Inventario (INV)](#fig-a3-diag-er-inv)<br>
[**Figura A.4.** Diagrama entidad-relación del subsistema de Contabilidad (CON)](#fig-a4-diag-er-con)<br>
[**Figura A.5.** Diagrama entidad-relación del subsistema de Ventas (VEN)](#fig-a5-diag-er-ven)<br>
[**Figura A.6.** Formulario Visual FoxPro: `clafrmclaveacceso`](#fig-a6-form-clafrmclaveacceso)<br>
[**Figura A.7.** Formulario Visual FoxPro: `clafrmuniopfecha`](#fig-a7-form-clafrmuniopfecha)<br>
[**Figura A.8.** Formulario Visual FoxPro: `claformainicio`](#fig-a8-form-claformainicio)<br>
[**Figura A.9.** Formulario Visual FoxPro: `frmven_movicompventa.scx`](#fig-a9-form-frmven-movicompventa)<br>
[**Figura A.10.** Formulario Visual FoxPro: `frmven_actualizafecha.scx`](#fig-a10-form-frmven-actualizafecha)<br>
[**Figura A.11.** Formulario Visual FoxPro: `frmven_resuventas.scx`](#fig-a11-form-frmven-resuventas)<br>
[**Figura A.12.** Formulario Visual FoxPro: `frmven_repplaniventa.scx`](#fig-a12-form-frmven-repplaniventa)<br>
[**Figura A.13.** Formulario Visual FoxPro: `frmcmp_movicompcompra.scx`](#fig-a13-form-frmcmp-movicompcompra)<br>

[**Figura A.14.** Formulario Visual FoxPro: `frmcmp_actualizafecha.scx`](#fig-a14-form-frmcmp_actualizafecha)<br>
[**Figura A.15.** Formulario Visual FoxPro: `frmcmp_resucompras.scx`](#fig-a15-form-frmcmp_resucompras)<br>
[**Figura A.16.** Formulario Visual FoxPro: `frmcmp_repplanillacompra.scx`](#fig-a16-form-frmcmp_repplanillacompra)<br>
[**Figura A.17.** Formulario Visual FoxPro: `frminv_movinventario.scx`](#fig-a17-form-frminv_movinventario)<br>
[**Figura A.18.** Formulario Visual FoxPro: `frmcon_moviasientos.scx`](#fig-a18-form-frmcon_moviasientos)<br>
[**Figura A.19.** Formulario Visual FoxPro: `frmcon_mantefileconta.scx`](#fig-a19-form-frmcon_mantefileconta)<br>

[**Figura C.1.** Topología de red y distribución de software de Enaco S.A. (Agencia Juliaca)](#fig-c1-topologia-red)<br>
[**Figura F.1.** Archivo ejecutable del microservicio PWA (`pwa-0.0.1-SNAPSHOT.jar`)](#fig-f1-archivo-jar-pwa)<br>
[**Figura F.2.** Registro del microservicio PWA en el dashboard de Eureka](#fig-f2-registro-pwa-eureka)<br>
[**Figura F.3.** Diálogo de instalación de la PWA en el navegador](#fig-f3-dialogo-instalacion-pwa)<br>
[**Figura F.4.** Acceso directo a la PWA instalado en el escritorio del sistema operativo](#fig-f4-acceso-directo-pwa)<br>
[**Figura F.5.** Archivos ejecutables `.jar` de los microservicios del lado del servidor](#fig-f5-archivos-jar-microservicios)<br>
[**Figura F.6.** Despliegue de microservicios del servidor en el dashboard de Eureka](#fig-f6-despliegue-eureka)<br>
[**Figura F.7.** Interfaz de Ingreso al Sistema (Login)](#fig-f7-interfaz-login)<br>
[**Figura F.8.** Interfaz para establecer Fecha y Área de Trabajo](#fig-f8-interfaz-fecha-area)<br>
[**Figura F.9.** Panel de inicio de la aplicación web](#fig-f9-panel-inicio)<br>
[**Figura F.10.** Interfaz para mantenimiento de año y generación de saldos iniciales](#fig-f10-interfaz-mantenimiento-anio)<br>
[**Figura F.11.** Interfaz para establecer fecha y área de trabajo dentro de la aplicación](#fig-f11-interfaz-fecha-area-app)<br>
[**Figura F.12.** Interfaz para el mantenimiento de comprobantes de venta](#fig-f12-interfaz-comprobantes-venta)<br>
[**Figura F.13.** Interfaz para el mantenimiento de fechas de venta](#fig-f13-interfaz-fechas-venta)<br>
[**Figura F.14.** Interfaz para el mantenimiento de comprobantes de compra](#fig-f14-interfaz-comprobantes-compra)<br>
[**Figura F.15.** Interfaz para el mantenimiento de fechas de compra](#fig-f15-interfaz-fechas-compra)<br>
[**Figura F.16.** Interfaz para generar guías de remisión y actas de inventario](#fig-f16-interfaz-guias-actas)<br>
[**Figura F.17.** Interfaz para generar Files Contables](#fig-f17-interfaz-files-contables)<br>
[**Figura F.18.** Interfaz para generar Asientos Contables](#fig-f18-interfaz-asientos-contables)<br>
[**Figura G.1.** Resumen de solicitudes HTTP para la arquitectura de microservicios](#fig-g1-resumen-http-microservicios)<br>
[**Figura G.2.** Datos de respuesta para la petición HTTP de venta en Juliaca (Microservicios)](#fig-g2-datos-respuesta-juliaca-micro)<br>
[**Figura G.3.** Datos de respuesta para la petición HTTP de venta en Ayaviri (Microservicios)](#fig-g3-datos-respuesta-ayaviri-micro)<br>
[**Figura G.9.** Resumen de solicitudes HTTP para la arquitectura monolítica](#fig-g9-resumen-http-monolitica)<br>
[**Figura G.10.** Datos de respuesta para la petición HTTP de venta en Juliaca (Monolítica)](#fig-g10-datos-respuesta-juliaca-mono)<br>

<div style="page-break-after: always;"></div>

## **ÍNDICE DE TABLAS**

<a id="índice-de-tablas"></a>

[**Tabla 1.** Volumen de Movimientos Comerciales en Enaco S.A. - Agencia Juliaca](#tabla-1)<br>
[**Tabla 2.** Formato Estándar para la Definición de Historias de Usuario](#tabla-2)<br>
[**Tabla 3.** Formato Estándar para la Definición de Tareas de Ingeniería](#tabla-3)<br>
[**Tabla 4.** Esquema de la Base de Datos Relacional de Enaco S.A.](#tabla-4)<br>
[**Tabla 5.** Estructura Lógica del Sistema de Información de Enaco S.A.](#tabla-5)<br>
[**Tabla 6.** Correspondencia entre Entidades de la Base de Datos y Formularios de Negocio](#tabla-a1)<br>
[**Tabla 7.** Desglose de Historias de Usuario y Tareas de Ingeniería para los Procesos Comerciales](#anexo-b-definicion-de-historias-de-usuario-y-tareas-de-ingenieria)<br>
[**Tabla 8.** Detalles de Implementación de la Aplicación de Página Única (SPA)](#tabla-e1)<br>
[**Tabla 9.** Resumen de Servicios Implementados en la Aplicación de Página Única](#tabla-e2)<br>
[**Tabla 10.** Detalles de Implementación de la Aplicación Web Progresiva (PWA)](#tabla-e3)<br>
[**Tabla 11.** Detalles de Implementación del Microservicio PWA](#tabla-11)<br>
[**Tabla 12.** Detalles de Implementación del Microservicio de Registro (Registry)](#tabla-12)<br>
[**Tabla 13.** Detalles de Implementación del Microservicio de Puerta de Enlace (Gateway)](#tabla-13)<br>
[**Tabla 14.** Detalles de Implementación del Microservicio Proxy](#tabla-14)<br>
[**Tabla 15.** Detalles de Implementación del Microservicio ENACO](#tabla-15)<br>
[**Tabla 16.** Recursos RESTful Expuestos por el Microservicio ENACO](#tabla-e9)<br>
[**Tabla 17.** Comparativa de Tiempo de Respuesta: Microservicios vs. Monolítico](#tabla-17)<br>
[**Tabla 18.** Comparativa de Disponibilidad: Microservicios vs. Monolítico](#tabla-18)<br>
[**Tabla 19.** Comparativa de Rendimiento: Microservicios vs. Monolítico](#tabla-19)<br>
[**Tabla 20.** Prueba T de Student para Muestras Independientes (Tiempo de Respuesta)](#tabla-20)<br>
[**Tabla 21.** Prueba T de Student para Muestras Independientes (Disponibilidad)](#tabla-21)<br>
[**Tabla 22.** Prueba T de Student para Muestras Independientes (Rendimiento)](#tabla-22)<br>
[**Tabla A.1.** Entidades y Formularios Clave de los Procesos Comerciales](#tabla-a1)<br>
[**Tabla C.1.** Especificaciones Técnicas del Servidor de Pruebas de Enaco S.A.](#tabla-c1)<br>
[**Tabla D.1.** Comprobantes de Venta Diarios Generados por Unidad Operativa](#tabla-d1)<br>
[**Tabla G.1.** Resultados Agregados de la Prueba de Carga (Microservicios)](#tabla-g1)<br>
[**Tabla G.2.** Resultados de la Prueba de Carga para la Arquitectura Monolítica](#tabla-g2)<br>
[**Tabla H.1.** Matriz de Consistencia de la Investigación](#tabla-h1)<br>

<div style="page-break-after: always;"></div>

## **LISTA DE ACRÓNIMOS**

<a id="lista-de-acrónimos"></a>

<b id="acronimo-ajax">AJAX:</b> Asynchronous JavaScript and XML (JavaScript Asíncrono y XML)<br>
<b id="acronimo-api">API:</b> Application Programming Interface (Interfaz de Programación de Aplicaciones)<br>
<b id="acronimo-cmp">CMP:</b> Subsistema de Compras<br>
<b id="acronimo-con">CON:</b> Subsistema de Contabilidad<br>
<b id="acronimo-cvs">CVS:</b> Comma-Separated Values (Valores Separados por Comas)<br>
<b id="acronimo-devops">DevOps:</b> Development and Operations (Desarrollo y Operaciones)<br>
<b id="acronimo-enaco">ENACO S.A.:</b> Empresa Nacional de la Coca S.A.<br>
<b id="acronimo-html">HTML:</b> HyperText Markup Language (Lenguaje de Marcado de Hipertexto)<br>
<b id="acronimo-http">HTTP:</b> HyperText Transfer Protocol (Protocolo de Transferencia de Hipertexto)<br>
<b id="acronimo-https">HTTPS:</b> HyperText Transfer Protocol Secure (Protocolo Seguro de Transferencia de Hipertexto)<br>
<b id="acronimo-ibm">IBM:</b> International Business Machines<br>
<b id="acronimo-ic">IC:</b> Ingreso por Compras<br>
<b id="acronimo-ide">IDE:</b> Integrated Development Environment (Entorno de Desarrollo Integrado)<br>
<b id="acronimo-inv">INV:</b> Subsistema de Inventario<br>
<b id="acronimo-jar">JAR:</b> Java Archive (Archivo Java)<br>
<b id="acronimo-jdbc">JDBC:</b> Java Database Connectivity (Conectividad de Bases de Datos de Java)<br>
<b id="acronimo-jpa">JPA:</b> Java Persistence API (API de Persistencia de Java)<br>
<b id="acronimo-json">JSON:</b> JavaScript Object Notation (Notación de Objetos de JavaScript)<br>
<b id="acronimo-mge">MGE:</b> Subsistema de Mantenimiento General<br>
<b id="acronimo-orm">ORM:</b> Object-Relational Mapping (Mapeo Objeto-Relacional)<br>
<b id="acronimo-pwa">PWA:</b> Progressive Web Application (Aplicación Web Progresiva)<br>
<b id="acronimo-rest">REST:</b> Representational State Transfer (Transferencia de Estado Representacional)<br>
<b id="acronimo-sie">SIE:</b> Sistema de Información de Enaco<br>
<b id="acronimo-spa">SPA:</b> Single-Page Application (Aplicación de Página Única)<br>
<b id="acronimo-spss">SPSS:</b> Statistical Package for the Social Sciences (Paquete Estadístico para las Ciencias Sociales)<br>
<b id="acronimo-sv">SV:</b> Salida por Ventas<br>
<b id="acronimo-sw">SW:</b> Service Worker<br>
<b id="acronimo-tcp">TCP:</b> Transmission Control Protocol (Protocolo de Control de Transmisión)<br>
<b id="acronimo-uri">URI:</b> Uniform Resource Identifier (Identificador Uniforme de Recursos)<br>
<b id="acronimo-url">URL:</b> Uniform Resource Locator (Localizador Uniforme de Recursos)<br>
<b id="acronimo-ven">VEN:</b> Subsistema de Ventas<br>
<b id="acronimo-war">WAR:</b> Web Application Archive (Archivo de Aplicación Web)<br>
<b id="acronimo-xml">XML:</b> Extensible Markup Language (Lenguaje de Marcas Extensible)<br>

<div style="page-break-after: always;"></div>

## **RESUMEN**

<a id="resumen"></a>

La modernización de los sistemas gubernamentales hacia arquitecturas distribuidas en la nube se ha consolidado como tendencia global, impulsada por los beneficios demostrados en organizaciones líderes como Amazon, Google y Netflix, quienes han validado empíricamente las ventajas de apostar por tecnologias orientadas a microservicios sobre las arquitecturas monolíticas tradicionales. En el contexto peruano, las entidades públicas han reconocido la urgencia estratégica de modernizar sus sistemas heredados, dado que las limitaciones inherentes de las arquitecturas monolíticas generan degradación crítica del rendimiento, baja disponibilidad y restricciones severas de escalabilidad que comprometen la eficiencia operativa institucional. Esta investigación experimental, ejecutada en la Empresa Nacional de la Coca S.A. entre agosto de 2023 y julio de 2025, abordó la problemática específica de modernización del sistema transaccional empresarial mediante el diseño, implementación y validación científica de un modelo basado en arquitectura de microservicios para la implementación de una aplicación web utilizando Spring Cloud como alternativa superior al enfoque monolítico existente. La metodología aplicada fue de tipo experimental con diseño cuasi-experimental, comparando prototipos funcionalmente equivalentes desplegados en infraestructura productiva idéntica, ejecutando pruebas de carga y estrés controladas mediante Apache JMeter sobre escenarios operativos realistas fundamentados en datos históricos empresariales del período 2012-2017. Los resultados demostraron mejoras estadísticamente significativas del modelo propuesto, obteniendo 39.33% de mejora promedio en pruebas de carga nominal y 436.33% en pruebas de estrés máximo en los indicadores de tiempo de respuesta, disponibilidad y rendimiento, validados mediante pruebas T de Student con 95% de confianza estadística. La investigación concluye que la adopción de microservicios representa una solución técnicamente viable y de impacto cuantificable para optimizar la eficiencia, resiliencia y escalabilidad de sistemas de información en entidades públicas con características similares, estableciendo un precedente metodológico replicable para iniciativas de modernización tecnológica en el sector gubernamental peruano.

**Palabras Clave:** Microservicios, Arquitectura de Software, Rendimiento, Disponibilidad, Aplicación Web.

<div style="page-break-after: always;"></div>

## **ABSTRACT**

<a id="abstract"></a>

The digital transformation of governmental systems towards distributed architectures has consolidated as a growing trend worldwide, driven primarily by the benefits demonstrated in leading organizations such as Amazon, Google and Netflix, who have empirically validated the competitive advantages of microservices over traditional monolithic architectures. In the Peruvian context, public entities have recognized the strategic urgency of modernizing their legacy systems, given that the inherent limitations of monolithic architectures generate critical performance degradation, low availability and severe scalability restrictions that compromise institutional operational efficiency. This experimental research, executed at Empresa Nacional de la Coca S.A. between August 2023 and July 2025, addressed the specific problem of enterprise transactional system modernization through the design, implementation and scientific validation of a model based on microservices architecture for web application implementation using Spring Cloud as a superior alternative to the existing monolithic approach. The applied methodology was experimental with quasi-experimental design, comparing functionally equivalent prototypes deployed on identical production infrastructure, executing controlled load and stress tests using Apache JMeter over realistic operational scenarios based on enterprise historical data from the 2012-2017 period. The results demonstrated statistically significant improvements of the proposed model, obtaining 39.33% average improvement in nominal load tests and 436.33% in maximum stress tests in response time, availability and performance indicators, validated through T-Student tests with 95% statistical confidence. The research concludes that the adoption of microservices represents a technically viable and quantifiably impactful solution to optimize efficiency, resilience and scalability of information systems in public entities with similar characteristics, establishing a replicable methodological precedent for technological modernization initiatives in the Peruvian governmental sector.

**Keywords:** Microservices, Software Architecture, Performance, Availability, Web Application.

# **I. INTRODUCCIÓN**

<a id="i-introducción"></a>

## **1.1. Descripción de la Realidad del Problema**

<a id="1-1-descripción-de-la-realidad-del-problema"></a>

Las empresas del sector público en el Perú, que históricamente lideraron la automatización de sus procesos mediante robustas aplicaciones de escritorio, enfrentan hoy un desafío crucial: la adaptación a un entorno tecnológico dinámico y exigente. La modernización mediante la migración a la nube se presenta como la solución natural; sin embargo, este proceso resulta complejo debido a las características inherentes de estas entidades, como modelos de negocio intrincados y una alta concurrencia de usuarios en horarios de oficina. El enfoque tradicional de desarrollo, centrado en arquitecturas monolíticas, agrava esta situación, ya que a mayor complejidad y concurrencia, los tiempos de respuesta se incrementan, la disponibilidad se limita y el rendimiento general se degrada.

La Empresa Nacional de la Coca S.A. ([ENACO S.A.](#acronimo-enaco)), entidad estatal responsable de la comercialización de la hoja de coca a través de 44 unidades operativas, es un caso paradigmático de esta situación. Su Sistema de Información ([SIE](#acronimo-sie)), desarrollado sobre una arquitectura monolítica con Visual FoxPro y SQL Server, ha alcanzado sus límites técnicos. Manifiesta problemas severos de rendimiento y escalabilidad, afectando directamente la eficiencia operativa, especialmente durante las horas de mayor demanda transaccional.

Esta obsolescencia tecnológica no solo impacta la productividad interna, sino que también limita la capacidad de la empresa para innovar y responder a las demandas del mercado digital actual. Como señala [Red Hat, Inc. (2021)](#ref-redhat-2021), aunque los beneficios de la modernización son claros, la transición para las entidades públicas es un desafío complejo. La presente investigación aborda directamente este desafío, proponiendo y validando un modelo de arquitectura de software moderno como una solución tangible y viable para la modernización del [SIE](#acronimo-sie) de [ENACO S.A.](#acronimo-enaco).

## **1.2. Formulación del Problema**

<a id="1-2-formulación-del-problema"></a>

### **1.2.1. Problema General**

<a id="1-2-1-problema-general"></a>

¿La implementación de un modelo basado en arquitectura de microservicios, utilizando Spring Cloud, para la aplicación web de la Empresa Nacional de la Coca S.A. ([ENACO S.A.](#acronimo-enaco)), mejora significativamente el rendimiento, la disponibilidad y el tiempo de respuesta en comparación con una aplicación web basada en una arquitectura monolítica?

### **1.2.2. Problemas Específicos**

<a id="1-2-2-problemas-específicos"></a>

1. ¿En qué medida el tiempo de respuesta de la aplicación web de [ENACO S.A.](#acronimo-enaco) mejora al implementar un modelo basado en arquitectura de microservicios en comparación con una arquitectura monolítica?

2. ¿En qué medida la disponibilidad de la aplicación web de [ENACO S.A.](#acronimo-enaco) bajo carga concurrente mejora al implementar un modelo basado en arquitectura de microservicios en comparación con una arquitectura monolítica?

3. ¿En qué medida el rendimiento, medido en transacciones por segundo, de la aplicación web de [ENACO S.A.](#acronimo-enaco) mejora al implementar un modelo basado en arquitectura de microservicios en comparación con una arquitectura monolítica?

## **1.3. Objetivos de la Investigación**

<a id="1-3-objetivos-de-la-investigación"></a>

### **1.3.1. Objetivo General**

<a id="1-3-1-objetivo-general"></a>

Determinar si la implementación de un modelo basado en arquitectura de microservicios utilizando Spring Cloud para la aplicación web de la Empresa Nacional de la Coca S.A. mejora significativamente el tiempo de respuesta, la disponibilidad y el rendimiento en comparación con una aplicación web de referencia basada en una arquitectura monolítica.

### **1.3.2. Objetivos Específicos**

<a id="1-3-2-objetivos-específicos"></a>

1. Identificar los requerimientos funcionales y no funcionales de los procesos comerciales de [ENACO S.A.](#acronimo-enaco) a partir de su sistema de información actual.

2. Diseñar la arquitectura de software del modelo de microservicios, definiendo sus componentes, límites de contexto y patrones de comunicación.

3. Implementar un prototipo funcional de la aplicación web de [ENACO S.A.](#acronimo-enaco) utilizando el modelo de microservicios propuesto.

4. Implementar una versión funcionalmente equivalente de la aplicación web con una arquitectura monolítica para servir como base de comparación controlada.

5. Evaluar comparativamente ambos prototipos (microservicios vs. monolítico) mediante pruebas de carga y estrés, midiendo cuantitativamente los indicadores de tiempo de respuesta, disponibilidad y rendimiento.

## **1.4. Hipótesis de la Investigación**

<a id="1-4-hipótesis-de-la-investigación"></a>

### **1.4.1. Hipótesis General**

<a id="1-4-1-hipótesis-general"></a>

El modelo basado en arquitectura de microservicios para la aplicación web de la Empresa Nacional de la Coca S.A. ([ENACO S.A.](#acronimo-enaco)), implementado con Spring Cloud, funciona significativamente mejor en términos de tiempo de respuesta, disponibilidad y rendimiento, en comparación con la aplicación web implementada con arquitectura monolítica.

### **1.4.2. Hipótesis Específicas**

<a id="1-4-2-hipótesis-específicas"></a>

1. El tiempo de respuesta promedio de la aplicación implementada con el modelo de microservicios es significativamente menor en comparación con la aplicación implementada con arquitectura monolítica.

2. La disponibilidad de la aplicación implementada con el modelo de microservicios es significativamente mayor en comparación con la aplicación implementada con arquitectura monolítica.

3. El rendimiento (transacciones por segundo) de la aplicación implementada con el modelo de microservicios es significativamente mayor en comparación con la aplicación implementada con arquitectura monolítica.

## **1.5. Justificación**

<a id="1-5-justificación"></a>

La relevancia de esta investigación es doble. En el plano **práctico**, ofrece una solución tangible y validada a un problema real y urgente que enfrenta [ENACO S.A.](#acronimo-enaco), proporcionando una hoja de ruta técnica para su modernización tecnológica. Los resultados pueden guiar directamente las decisiones de inversión en infraestructura y desarrollo de la empresa. En el plano **teórico y metodológico**, los hallazgos de este estudio sirven como un caso de estudio empírico y cuantitativo para otras entidades del sector público peruano que enfrentan desafíos similares con sistemas heredados. Al cuantificar los beneficios de una migración a microservicios en un contexto nacional específico, esta tesis pretende motivar y orientar futuras iniciativas de transformación digital en el Estado, demostrando que la adopción de arquitecturas modernas se traduce en mejoras medibles en la eficiencia y calidad del servicio público.

# **II. REVISIÓN DE LITERATURA**

<a id="ii-revisión-de-literatura"></a>

## **2.1. Marco Teórico**

<a id="2-1-marco-teórico"></a>

### **2.1.1. Arquitectura de Aplicaciones Web**

<a id="2-1-1-arquitectura-de-aplicaciones-web"></a>

Una arquitectura de aplicaciones describe los patrones y técnicas utilizadas para diseñar y desarrollar una aplicación. Proporciona un plan estructurado y un conjunto de prácticas recomendadas para asegurar que la aplicación resultante sea robusta, mantenible y escalable. Típicamente, esta arquitectura se divide en servicios de _frontend_, que gestionan la interacción y experiencia del usuario, y servicios de _backend_, que se encargan del acceso a datos, la lógica de negocio y la integración con otros sistemas ([Red Hat, Inc., 2023a](#ref-redhat-2023a)).

### **2.1.2. Arquitectura Monolítica**

<a id="2-1-2-arquitectura-monolítica"></a>

La arquitectura monolítica es un modelo tradicional donde todas las funcionalidades de una aplicación están contenidas en una única base de código, empaquetada y desplegada como una sola unidad. En este modelo, los componentes están fuertemente acoplados, lo que implica que cualquier modificación, actualización o escalado de una funcionalidad afecta a toda la aplicación. Si bien este enfoque puede simplificar el desarrollo inicial, tiende a generar problemas de complejidad, escalabilidad y mantenimiento a medida que la aplicación crece ([Red Hat, Inc., 2023a](#ref-redhat-2023a)).

### **2.1.3. Arquitectura de Microservicios**

<a id="2-1-3-arquitectura-de-microservicios"></a>

Los microservicios son un enfoque arquitectónico y organizativo para el desarrollo de software donde una aplicación se compone de pequeños servicios independientes, cada uno enfocado en una capacidad de negocio específica. Estos servicios se comunican entre sí a través de Interfaces de Programación de Aplicaciones ([API](#acronimo-api)) bien definidas. Esta modularidad permite que cada servicio sea desarrollado, desplegado y escalado de forma autónoma, lo que facilita la agilidad, la resiliencia y la libertad para adoptar diferentes tecnologías según las necesidades de cada servicio ([Amazon Web Services, Inc., 2023](#ref-aws-2023)).

### **2.1.4. Aplicación de Página Única (SPA)**

<a id="2-1-4-aplicación-de-página-única-spa"></a>

Una Aplicación de Página Única ([SPA](#acronimo-spa)) es una aplicación web que funciona dentro de una sola página HTML. En lugar de recargar la página completa desde el servidor con cada interacción del usuario, una [SPA](#acronimo-spa) carga dinámicamente el contenido y actualiza la vista actual. Este comportamiento, generalmente habilitado por frameworks de JavaScript como Angular, resulta en una experiencia de usuario más fluida y rápida, similar a la de una aplicación de escritorio ([Google, 2023](#ref-google-2023)).

### **2.1.5. Aplicación Web Progresiva (PWA)**

<a id="2-1-5-aplicación-web-progresiva-pwa"></a>

Las Aplicaciones Web Progresivas ([PWA](#acronimo-pwa)) utilizan las capacidades más modernas de los navegadores para ofrecer una experiencia de usuario similar a la de una aplicación nativa. Para ser considerada una [PWA](#acronimo-pwa), una aplicación debe cumplir tres criterios técnicos: ser servida a través de un protocolo seguro ([HTTPS](#acronimo-https)), utilizar uno o más _Service Workers_ ([SW](#acronimo-sw)) para gestionar el caché y habilitar funcionalidades offline, y disponer de un archivo de manifiesto que describa su configuración para la instalación en el dispositivo del usuario ([Mozilla Developer Network, 2023](#ref-mozilla-2023)).

### **2.1.6. API, REST y RESTful**

<a id="2-1-6-api-rest-y-restful"></a>

Una **[API](#acronimo-api)** es un conjunto de definiciones y protocolos que permite a diferentes aplicaciones de software comunicarse entre sí, abstrayendo la complejidad de sus implementaciones internas ([Red Hat, Inc., 2023b](#ref-redhat-2023b)). **[REST](#acronimo-rest)**, o Transferencia de Estado Representacional, es un estilo arquitectónico que define un conjunto de restricciones para la creación de servicios web. Las [API](#acronimo-api) que se adhieren a los principios de [REST](#acronimo-rest) se denominan **API RESTful**. Estas se caracterizan por ser sin estado (stateless), tener una interfaz uniforme y comunicarse típicamente a través del protocolo [HTTP](#acronimo-http) ([Red Hat, Inc., 2023c](#ref-redhat-2023c)).

### **2.1.7. Pruebas de Carga y Estrés: Fundamentos Teóricos**

<a id="2-1-7-pruebas-de-carga-y-estrés-fundamentos-teóricos"></a>

Las pruebas de rendimiento de software son esenciales para garantizar la calidad y la fiabilidad de una aplicación. Dentro de esta disciplina, las **pruebas de carga** y las **pruebas de estrés** son dos técnicas complementarias pero con objetivos distintos. Las **pruebas de carga** se diseñan para evaluar el comportamiento del sistema bajo una carga de trabajo esperada y normal, simulando el número de usuarios concurrentes previsto durante las operaciones pico. Su objetivo es identificar cuellos de botella y verificar que el sistema cumple con los acuerdos de nivel de servicio (SLA) en condiciones realistas. Por otro lado, las **pruebas de estrés** llevan al sistema más allá de sus límites operativos normales, incrementando la carga hasta que el sistema falla. El propósito de estas pruebas es determinar el punto de quiebre del sistema y observar cómo se recupera de una falla, evaluando así su robustez y resiliencia ([Atlassian, 2023b](#ref-atlassian-2023-stress)). La correcta aplicación de ambas técnicas es fundamental para validar la escalabilidad y estabilidad de una arquitectura de software.

## **2.2. Antecedentes de la Investigación**

<a id="2-2-antecedentes-de-la-investigación"></a>

La transición de arquitecturas monolíticas a microservicios es un tema de creciente interés académico y aplicado. A continuación, se presenta una revisión sistematizada de investigaciones relevantes que fundamentan este estudio.

### **2.2.1. Antecedentes Internacionales**

<a id="2-2-1-antecedentes-internacionales"></a>

El estudio de [Chulca y Molina (2020)](#ref-chulca-2020) sobre la migración del Sistema de Gestión de Laboratorios (SISLAB) en Ecuador es metodológicamente relevante para la presente investigación, ya que aplica un proceso estructurado de cuatro fases (comprensión, descomposición, asociación y validación) para transformar un sistema monolítico heredado en una arquitectura de microservicios funcional. Sus pruebas de estrés reportaron tiempos de respuesta promedio de 31-34 milisegundos bajo 2000 peticiones concurrentes, estableciendo una línea base cuantitativa del rendimiento de microservicios en contextos académicos latinoamericanos. Una de sus conclusiones clave es la necesidad crítica de colaborar con expertos funcionales del sistema original debido a la existencia de lógica de negocio no documentada, un desafío común en sistemas heredados como el de [ENACO S.A.](#acronimo-enaco), validando la importancia del análisis exhaustivo de requerimientos realizado en esta investigación.

Por su parte, [Moreno (2022)](#ref-moreno-2022) propone un "Modelo de Evolución Arquitectónica" específicamente diseñado para el sistema de admisiones de la Universidad Nacional de Colombia, institución pública con características operativas similares a [ENACO S.A.](#acronimo-enaco) Su principal aporte metodológico es una estrategia de transición incremental que evita la interrupción del servicio mediante la implementación de patrones arquitectónicos como el _Strangler Fig_ y un _API Gateway_ centralizado. Este enfoque es particularmente valioso para entidades como [ENACO S.A.](#acronimo-enaco), donde la continuidad operativa durante las transacciones comerciales diarias es un requisito no negociable para el funcionamiento del negocio.

[Flores (2020)](#ref-flores-2020) implementa una arquitectura de microservicios utilizando Spring Cloud para una federación deportiva en Ecuador y valida su producto mediante la aplicación rigurosa de la norma internacional ISO/IEC 25022 para evaluación de calidad de software. Este antecedente destaca por su enfoque científico en la validación de resultados, obteniendo una calificación cuantitativa de **80.86% de calidad en uso**, lo que demuestra la viabilidad técnica y metodológica de aplicar estándares internacionales para validar arquitecturas de microservicios, respaldando el enfoque de evaluación comparativa empleado en la presente investigación.

### **2.2.2. Antecedentes Nacionales**

<a id="2-2-2-antecedentes-nacionales"></a>

En el ámbito peruano, destaca la investigación de [Ruiz (2020)](#ref-ruiz-2020), quien desarrolla un "Modelo Emergente de Microservicios" específicamente para la División de Desarrollo de Software Aduanero de la SUNAT, entidad de criticidad operativa equivalente a [ENACO S.A.](#acronimo-enaco) in el sector público nacional. Este trabajo es de alta relevancia contextual y metodológica por abordar la modernización tecnológica en una institución estatal peruana con requerimientos de alta disponibilidad y volúmenes transaccionales significativos. Aplicando un diseño pre-experimental riguroso, Ruiz realizó una comparación cuantitativa exhaustiva entre el nuevo modelo de microservicios y el sistema monolítico existente, reportando mejoras sustanciales y estadísticamente validadas: **75.17% de mejora en el tiempo de respuesta**, **20% de incremento en disponibilidad** y **195% de aumento en rendimiento** bajo condiciones de carga controlada. Estos resultados, validados mediante pruebas estadísticas apropiadas, proporcionan una fuerte evidencia empírica del impacto positivo y medible de los microservicios en el sector público nacional, estableciendo un precedente cuantitativo directo para la presente investigación en [ENACO S.A.](#acronimo-enaco)

### **2.2.3. Antecedentes Regionales**

<a id="2-2-3-antecedentes-regionales"></a>

A nivel regional, el trabajo de [Ruelas (2018)](#ref-ruelas-2018), desarrollado en la Universidad Nacional del Altiplano, propone un modelo de composición de microservicios para una aplicación de comercio electrónico utilizando Kubernetes. Este artículo es fundamental para la presente tesis, ya que no solo comparte el contexto institucional, sino que también emplea una metodología experimental similar, basada en pruebas de carga para comparar una arquitectura de microservicios con una monolítica. Los hallazgos de Ruelas son contundentes, reportando una mejora global del **104%** en los indicadores de rendimiento, disponibilidad y tiempo de respuesta, validando empíricamente la superioridad del modelo propuesto.

### **2.2.4. Síntesis y Relevancia de Antecedentes**

<a id="2-2-4-síntesis-y-relevancia-de-antecedentes"></a>

La revisión de la literatura revela un consenso claro y patrones consistentes. Primero, todos los estudios que realizan una comparación cuantitativa (p. ej., [Ruelas, 2018](#ref-ruelas-2018); [Ruiz, 2020](#ref-ruiz-2020)) reportan mejoras significativas y medibles en indicadores clave de rendimiento, lo que valida la hipótesis central de esta investigación. Segundo, la migración desde arquitecturas monolíticas es un proceso complejo que requiere metodologías estructuradas ([Chulca & Molina, 2020](#ref-chulca-2020); [Moreno, 2022](#ref-moreno-2022)) y un profundo conocimiento del dominio de negocio. Tercero, el stack tecnológico basado en el ecosistema Spring (Spring Boot, Spring Cloud) emerge como una opción robusta y validada para la implementación de microservicios tanto en contextos académicos como empresariales ([Flores, 2020](#ref-flores-2020)). Estos antecedentes proporcionan un sólido fundamento teórico y empírico para la presente investigación, confirmando la relevancia del problema y la idoneidad de la metodología y tecnología seleccionadas para el caso de estudio de [ENACO S.A.](#acronimo-enaco).

# **III. MATERIALES Y MÉTODOS**

<a id="iii-materiales-y-métodos"></a>

Este capítulo describe en detalle los recursos, herramientas, técnicas y procedimientos utilizados para llevar a cabo la investigación desarrollada entre agosto de 2023 y julio de 2025. Se especifica el entorno del estudio, las características de la población y la muestra, así como la metodología de investigación y los métodos específicos de desarrollo y evaluación empleados.

## **3.1. Lugar de Estudio**

<a id="3-1-lugar-de-estudio"></a>

La presente investigación se ejecutó íntegramente en la infraestructura tecnológica de la **Empresa Nacional de la Coca S.A. - Agencia Juliaca**, ubicada en la región de Puno, Perú. El despliegue, la configuración y las pruebas comparativas de las arquitecturas de microservicios y monolítica se realizaron en el servidor de producción de dicha agencia durante el periodo de investigación comprendido entre agosto de 2023 y julio de 2025. Esta decisión metodológica garantiza que los resultados obtenidos reflejen con alta fidelidad el comportamiento de las aplicaciones en un entorno operativo real. Las especificaciones técnicas detalladas del servidor se presentan en la [Tabla C.1](#tabla-c1).

## **3.2. Población**

<a id="3-2-población"></a>

La población de estudio estuvo conformada por el universo total de **empleados del área comercial** de las unidades operativas de [ENACO S.A.](#acronimo-enaco) adscritas a la Agencia Juliaca. Esta población constituye los usuarios finales directos del Sistema de Información Enaco ([SIE](#acronimo-sie)) y es responsable de ejecutar diariamente las transacciones comerciales que constituyen la carga de trabajo principal del sistema.

## **3.3. Muestra**

<a id="3-3-muestra"></a>

Para la definición de la muestra se empleó un **muestreo no probabilístico por conveniencia**, seleccionando una carga de trabajo representativa basada en el análisis de datos históricos del periodo 2012-2017 proporcionados por [ENACO S.A.](#acronimo-enaco) La muestra se fundamentó en dos criterios principales:

1. **Usuarios Concurrentes:** Se determinó un total de **9 usuarios concurrentes**, basándose en la distribución del personal comercial en las planillas de las agencias más activas: Juliaca (3), Ayaviri (1), Azángaro (1), Juli (1), Sandia (1), Arequipa (1) y Puno (1). Este número representa un escenario realista de máxima concurrencia durante las horas pico de operación según los registros históricos analizados.

2. **Movimientos Comerciales Críticos:** Se identificaron **7 tipos de movimientos comerciales** de alta frecuencia que abarcan el ciclo completo de las operaciones de [ENACO S.A.](#acronimo-enaco) (seis de venta y uno de compra), determinados a partir del análisis cuantitativo de los datos históricos de cinco años (2012-2017) como se detalla en el análisis de carga transaccional del [Anexo D](#anexo-d-analisis-de-carga-transaccional).

La muestra para las pruebas de carga se calculó como el producto de ambos factores (9 usuarios × 7 tipos de movimientos), resultando en una carga simulada objetivo de **63 peticiones por segundo**. Esta carga representó tanto las pruebas de carga realistas (7 peticiones por segundo) como las pruebas de estrés máximo (63 peticiones por segundo) utilizadas en los planes de prueba de Apache JMeter para evaluar el comportamiento de ambas arquitecturas bajo condiciones operativas controladas.

## **3.4. Método y Diseño de Investigación**

<a id="3-4-método-y-diseño-de-investigación"></a>

La investigación sigue un **método experimental**, ya que se manipula deliberadamente la variable independiente —el _tipo de arquitectura de software_ (microservicios vs. monolítica)— para observar y medir sus efectos sobre las variables dependientes: _tiempo de respuesta_, _disponibilidad_ y _rendimiento_.

El diseño es **cuasi-experimental** con un enfoque **hipotético-deductivo**. Se parte de la hipótesis de que la arquitectura de microservicios es superior en los indicadores clave y se procede a verificarla mediante la construcción y comparación controlada de dos artefactos de software funcionalmente idénticos pero arquitectónicamente distintos, desplegados sobre la misma infraestructura de hardware.

## **3.5. Técnicas y Herramientas Metodológicas**

<a id="3-5-técnicas-y-herramientas-metodológicas"></a>
s

### **3.5.1. Metodología de Desarrollo Ágil**

<a id="3-5-1-metodología-de-desarrollo-ágil"></a>

Para el ciclo de vida del desarrollo de ambos prototipos (microservicios y monolítico), se adoptó la metodología **SCRUM**. Este enfoque permitió un desarrollo iterativo e incremental, facilitando la adaptación continua y la validación temprana de los requerimientos funcionales. Se utilizaron las técnicas de **Historias de Usuario** para la especificación de requerimientos (ver formato en [Tabla 2](#tabla-2)) y **Tareas de Ingeniería** para la planificación detallada del desarrollo (ver formato en [Tabla 3](#tabla-3)).

#### **Tabla 1: Volumen de Movimientos Comerciales en Enaco S.A. - Agencia Juliaca.** {#tabla-1}

| Unidad Operativa | Ventas/día | Compras/día | Inventario/día | Contabilidad/día | Total/día | Participación (%) |
| :--------------- | :--------: | :---------: | :------------: | :--------------: | :-------: | :---------------: |
| JULIACA          |     43     |     11      |       57       |        70        |    180    |        26%        |
| AYAVIRI          |     38     |      0      |       38       |        48        |    124    |        18%        |
| AZÁNGARO         |     21     |      0      |       21       |        27        |    68     |        10%        |
| JULI             |     18     |      0      |       19       |        25        |    62     |        9%         |
| SANDIA           |     0      |     20      |       21       |        20        |    62     |        9%         |
| AREQUIPA         |     38     |      0      |       38       |        46        |    122    |        18%        |
| PUNO             |     18     |      0      |       18       |        27        |    63     |        9%         |
| **TOTAL**        |  **175**   |   **31**    |    **212**     |     **262**      |  **681**  |     **100%**      |

_Fuente: [Anexo D](#anexo-d-analisis-de-carga-transaccional)._

#### **Tabla 2: Formato Estándar para la Definición de Historias de Usuario.** {#tabla-2}

| **HISTORIA DE USUARIO** |                                                       |
| :---------------------- | :---------------------------------------------------- |
| **Número:**             | Identificador único de la historia.                   |
| **Nombre:**             | Título descriptivo de la funcionalidad.               |
| **Como [Rol]:**         | El tipo de usuario que se beneficia.                  |
| **Quiero [Objetivo]:**  | La acción o meta que el usuario desea alcanzar.       |
| **Para [Beneficio]:**   | El valor o razón de negocio detrás del requerimiento. |

_Fuente: Adaptado de [Atlassian (2023)](#ref-atlassian-2023)._

#### **Tabla 3: Formato Estándar para la Definición de Tareas de Ingeniería.** {#tabla-3}

| **TAREA DE INGENIERÍA** |                                                  |
| :---------------------- | :----------------------------------------------- |
| **Número de Tarea:**    | Identificador único de la tarea.                 |
| **Historia Asociada:**  | ID de la historia de usuario a la que pertenece. |
| **Nombre de Tarea:**    | Descripción técnica de la actividad a realizar.  |
| **Puntos Estimados:**   | Esfuerzo estimado (ej. en días).                 |
| **Responsable:**        | Programador o equipo asignado.                   |
| **Descripción:**        | Detalles técnicos de la implementación.          |

_Fuente: Elaboración propia._

### **3.5.2. Pruebas de Carga y Estrés Aplicadas**

<a id="3-5-2-pruebas-de-carga-y-estrés-aplicadas"></a>

Se empleó un método de pruebas de carga y estrés automatizadas para evaluar el rendimiento de los sistemas. Los criterios de evaluación, basados en los principios de rendimiento de aplicaciones web ([Atlassian, 2023b](#ref-atlassian-2023-stress)), fueron los siguientes:

- **Tiempo de Respuesta (Response Time):** Medido en milisegundos (ms), es el tiempo total transcurrido desde que el cliente inicia una solicitud hasta que recibe la respuesta completa del servidor.
- **Disponibilidad (Availability):** Medida como el porcentaje de solicitudes respondidas exitosamente sobre el total de solicitudes enviadas durante el periodo de prueba.
- **Rendimiento (Throughput):** Definido como la cantidad de solicitudes que el sistema es capaz de procesar por unidad de tiempo, medido en peticiones por segundo o minuto.

## **3.6. Stack Tecnológico Empleado**

<a id="3-6-stack-tecnológico-empleado"></a>

A continuación, se detallan las herramientas y tecnologías utilizadas en el desarrollo y la evaluación de la investigación.

### **3.6.1. Descubrimiento de Servicios: Eureka**

<a id="3-6-1-descubrimiento-de-servicios-eureka"></a>

Se utilizó Eureka, un servidor de registro y descubrimiento de servicios desarrollado por Netflix y parte del ecosistema Spring Cloud. Su función es mantener un catálogo dinámico de todas las instancias de microservicios activas, permitiendo que se comuniquen entre sí sin necesidad de conocer sus ubicaciones de red estáticas, lo cual es fundamental para la resiliencia y el balanceo de carga ([Baeldung, 2023](#ref-baeldung-2023)). La arquitectura de alta disponibilidad de Eureka, como se muestra en la [Figura 1](#fig1-arq-netflix-eureka), es un referente en la industria.

#### **Figura 1: Arquitectura multirregión de alta disponibilidad desplegada por Netflix.** {#fig1-arq-netflix-eureka}

![Arquitectura multirregión de alta disponibilidad desplegada por Netflix.](media/fig1-arq-netflix-eureka.png)<br>
_Fuente: Adaptado de la documentación de Netflix Eureka._

### **3.6.2. Gestión de Proyectos: Apache Maven**

<a id="3-6-2-gestión-de-proyectos-apache-maven"></a>

Se empleó Apache Maven como herramienta para la gestión del ciclo de vida y las dependencias del proyecto. Maven estandarizó el proceso de construcción, compilación y empaquetado de los artefactos `.jar` de cada microservicio, asegurando la consistencia y reproducibilidad del entorno de desarrollo y despliegue ([Apache Software Foundation, 2023b](#ref-apache-2023b)).

### **3.6.3. Pruebas de Rendimiento: Apache JMeter**

<a id="3-6-3-pruebas-de-rendimiento-apache-jmeter"></a>

Se utilizó Apache JMeter para la ejecución de las pruebas de carga y rendimiento. Esta herramienta permitió simular la carga concurrente de 9 usuarios realizando hasta 63 peticiones por segundo, así como recolectar y agregar las métricas de tiempo de respuesta, disponibilidad y rendimiento para ambas arquitecturas ([Apache Software Foundation, 2023a](#ref-apache-2023a)).

### **3.6.4. Lenguaje Backend: Java**

<a id="3-6-4-lenguaje-backend-java"></a>

Se seleccionó el lenguaje de programación Java como la base para el desarrollo del backend de ambas aplicaciones, debido a su robustez, madurez, rendimiento y el vasto ecosistema de herramientas y librerías disponibles, especialmente dentro del entorno Spring ([Oracle, 2023](#ref-oracle-2023)).

### **3.6.5. Frameworks Backend: Spring Boot y Spring Cloud**

<a id="3-6-5-frameworks-backend-spring-boot-y-spring-cloud"></a>

**Spring Boot** fue el framework principal para la creación de las aplicaciones, simplificando drásticamente la configuración y el despliegue de servicios autocontenidos ([Pivotal Software, Inc., 2023a](#ref-spring-2023a)). Por su parte, **Spring Cloud** proporcionó el conjunto de herramientas para implementar los patrones de sistemas distribuidos necesarios para la arquitectura de microservicios, incluyendo la integración nativa con Eureka (descubrimiento de servicios) y Spring Cloud Gateway (enrutamiento de [API](#acronimo-api)) ([Pivotal Software, Inc., 2023b](#ref-spring-2023b)).

### **3.6.6. Framework Frontend: Angular**

<a id="3-6-6-framework-frontend-angular"></a>

Para el desarrollo del frontend, se utilizó Angular, un framework de JavaScript mantenido por Google. Permitió la construcción de una Aplicación de Página Única ([SPA](#acronimo-spa)) moderna, responsiva y de alto rendimiento, proporcionando una experiencia de usuario fluida y completamente desacoplada de la lógica del backend ([Google, 2023](#ref-google-2023)).

# **IV. RESULTADOS Y DISCUSIÓN**

<a id="iv-resultados-y-discusión"></a>

## **4.1. Resultados**

<a id="4-1-resultados"></a>

Los resultados se presentan en correspondencia directa con los objetivos específicos definidos en el [Capítulo I](#1-3-objetivos-de-la-investigación).

### **4.1.1. Identificación y Análisis de Requerimientos (O.E. 1)**

<a id="4-1-1-identificación-y-análisis-de-requerimientos-oe-1"></a>

El primer objetivo se centró en la identificación de los requerimientos de software de los procesos comerciales de [ENACO S.A.](#acronimo-enaco). Se realizó una ingeniería inversa exhaustiva del sistema [SIE](#acronimo-sie) existente.

#### **Análisis de la Base de Datos y Lógica de Negocio**

El análisis partió del esquema de la base de datos MSSQL Server y la estructura del proyecto en Visual FoxPro. Se identificaron **49 entidades principales** (tablas) que modelan los procesos comerciales y **15 formularios clave** que encapsulan la lógica de negocio. La [Tabla A.1](#tabla-a1) detalla la correspondencia entre estas entidades y los formularios que las gestionan, información que fue crucial para comprender las reglas del negocio.

#### **Tabla 4: Esquema General de la Base de Datos de Enaco S.A.** {#tabla-4}

| Base de Datos | Tablas | Vistas | Procedimientos Almacenados |
| :------------ | :----: | :----: | :------------------------: |
| `sie_enaco`   |  395   |  401   |            1231            |

_Fuente: Base de datos del SIE de ENACO S.A. - Agencia Juliaca._

#### **Tabla 5: Estructura General del Sistema de Información de Enaco S.A.** {#tabla-5}

| Proyecto Visual FoxPro | Formularios | Programas | Informes | Clases |
| :--------------------- | :---------: | :-------: | :------: | :----: |
| `sie_enaco.exe`        |     771     |    708    |   705    |   29   |

_Fuente: Ejecutable del SIE de ENACO S.A. - Unidad Operativa Juliaca._

El **Diagrama Entidad-Relación** consolidado de los procesos comerciales se presenta en la [Figura 2](#fig2-diag-er-procesos-comerciales), mostrando las interconexiones entre los subsistemas de Mantenimiento General ([MGE](#acronimo-mge)), Ventas ([VEN](#acronimo-ven)), Compras ([CMP](#acronimo-cmp)), Inventario ([INV](#acronimo-inv)) y Contabilidad ([CON](#acronimo-con)).

#### **Figura 2: Diagrama entidad-relación de los procesos comerciales de Enaco S.A.** {#fig2-diag-er-procesos-comerciales}

![Diagrama entidad-relación de los procesos comerciales de Enaco S.A.](media/fig2-diag-er-procesos-comerciales.png)
_Fuente: Elaboración propia a partir del análisis de la base de datos del SIE (ver [Anexo A](#anexo-a-ingenieria-inversa-del-sistema-legado) para diagramas detallados)._

#### **Especificación de Requerimientos Funcionales**

Los requerimientos funcionales se especificaron mediante un **Diagrama de Casos de Uso**, ilustrado en la [Figura 3](#fig3-casos-uso-procesos-comerciales), que define la interacción del usuario comercial con el sistema. Posteriormente, estos casos de uso se tradujeron en **8 Historias de Usuario** principales, las cuales se desglosaron en **14 Tareas de Ingeniería**. El desglose completo de cada historia y tarea se encuentra en el [Anexo B](#anexo-b-definicion-de-historias-de-usuario-y-tareas-de-ingenieria).

#### **Figura 3: Diagrama de casos de uso de los procesos comerciales de Enaco S.A.** {#fig3-casos-uso-procesos-comerciales}

![Diagrama de casos de uso de los procesos comerciales de Enaco S.A.](media/fig3-casos-uso-procesos-comerciales.png)
_Fuente: Elaboración propia a partir del análisis funcional del SIE._

### **4.1.2. Diseño Arquitectónico del Modelo de Microservicios (O.E. 2)**

<a id="4-1-2-diseño-arquitectónico-del-modelo-de-microservicios-oe-2"></a>

Basado en los requerimientos identificados y el análisis del entorno operativo, se diseñó la arquitectura de microservicios propuesta. La [Figura 4](#fig4-arq-microservicios-propuesta) presenta el diagrama arquitectónico final, el cual se estructura en torno a cinco tipos de microservicios y una base de datos distribuida por unidad operativa.

#### **Figura 4: Arquitectura de microservicios propuesta para la aplicación web de Enaco S.A.** {#fig4-arq-microservicios-propuesta}

![Arquitectura de microservicios propuesta para la aplicación web de Enaco S.A.](media/fig4-arq-microservicios-propuesta.png)
_Fuente: Elaboración propia._

La arquitectura se compone de los siguientes elementos clave:

1. **Microservicio Cliente (`MS-PWA`):** La aplicación frontend desarrollada en Angular, que funciona como una Aplicación Web Progresiva ([PWA](#acronimo-pwa)) e interactúa directamente con el usuario.
2. **Microservicio de Puerta de Enlace (`MS-Gateway`):** Un [API](#acronimo-api) Gateway que actúa como punto de entrada único para todas las peticiones del cliente, centralizando la seguridad, el enrutamiento y otras responsabilidades transversales.
3. **Microservicio de Registro (`MS-Registry`):** El servidor de registro y descubrimiento (Eureka), donde cada instancia de microservicio se registra al iniciar, permitiendo la localización dinámica.
4. **Microservicio Proxy (`MS-Proxy`):** Un microservicio agregador que consume datos de diferentes instancias del microservicio de negocio para consolidar información a nivel de agencia (p. ej., para reportes gerenciales).
5. **Microservicio de Negocio (`MS-ENACO`):** El microservicio principal que encapsula la lógica de negocio de los procesos comerciales. Se diseñó para ser desplegado en **7 instancias independientes**, una por cada base de datos de las agencias bajo estudio, garantizando así el aislamiento de datos y la escalabilidad horizontal.

Para exponer las funcionalidades, se diseñaron **95 endpoints RESTful** en el microservicio `MS-ENACO`, cubriendo todas las operaciones de los módulos comerciales. Estos endpoints, detallados en la [Tabla 16](#tabla-e9), son consumidos por la aplicación cliente a través del `MS-Gateway`.

### **4.1.3. Implementación del Prototipo con Microservicios (O.E. 3)**

<a id="4-1-3-implementación-del-prototipo-con-microservicios-oe-3"></a>

Siguiendo el diseño arquitectónico, se desarrolló e implementó exitosamente el prototipo funcional basado en la arquitectura de microservicios. A continuación se presentan los detalles de implementación más relevantes.

#### **Implementación del Cliente (Frontend)**

El frontend se construyó como una Aplicación de Página Única ([SPA](#acronimo-spa)) utilizando Angular. La arquitectura de esta [SPA](#acronimo-spa), como se ilustra en la [Figura 5](#fig5-arq-spa), se basa en componentes modulares que interactúan con servicios para consumir la [API](#acronimo-api) RESTful.

#### **Figura 5: Arquitectura de la Aplicación de Página Única (SPA).** {#fig5-arq-spa}

![Arquitectura de la Aplicación de Página Única.](media/fig5-arq-spa.png)
_Fuente: Elaboración propia._

Posteriormente, la [SPA](#acronimo-spa) se extendió para convertirla en una Aplicación Web Progresiva ([PWA](#acronimo-pwa)), habilitando capacidades offline y la posibilidad de "instalar" la aplicación en el dispositivo del usuario. La [Figura 6](#fig6-arq-pwa) muestra la arquitectura de la [PWA](#acronimo-pwa), donde el _Service Worker_ ([SW](#acronimo-sw)) actúa como un proxy entre la aplicación, el navegador y la red.

#### **Figura 6: Arquitectura de la Aplicación Web Progresiva (PWA).** {#fig6-arq-pwa}

![Arquitectura de la Aplicación Web Progresiva.](media/fig6-arq-pwa.png)
_Fuente: Elaboración propia._

En la [Figura 7](#fig7-compilacion-pwa) se aprecia la compilación en modo producción realizada con el comando -ng build --prod de la aplicación web progresiva.

#### **Figura 7: Compilación de la aplicación web progresiva (PWA)** {#fig7-compilacion-pwa}

![Compilación de la aplicación web progresiva](media/fig7-compilacion-pwa.png)
_Fuente: Elaboración propia._

En la [Figura 8](#fig-8) Se aprecia el resultado de los archivos compilados de la PWA que serán incluidos en los archivos estáticos del microservicio PWA.

#### **Figura 8: Archivos compilados de la SPA** {#fig8-archivos-spa}

![Archivos compilados de la SPA](media/fig8-archivos-spa.png)
_Fuente: Elaboración propia._

#### **Implementación del Servidor (Backend)**

El backend se implementó utilizando el stack de Spring Boot y Spring Cloud. Las siguientes tablas resumen los aspectos clave de la configuración de cada microservicio.

##### **Tabla 11: Detalles de Implementación del Microservicio PWA.** {#tabla-11}

| **`pom.xml` (Dependencias)**                                                                                                | **`PwaApplication.java` (Clase Principal)**                                              | **`application.yml` (Propiedades)**                                                                                     |
| :-------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| `<artifactId>spring-boot-starter-web</artifactId>`<br>`<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>` | `@SpringBootApplication`<br>`@EnableEurekaClient`<br>`public class PwaApplication {...}` | `spring:`<br>&nbsp;&nbsp;`application:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`name: PWA`<br>`server:`<br>&nbsp;&nbsp;`port: 4200` |

_Fuente: Extracto del código fuente._

##### **Tabla 12: Detalles de Implementación del Microservicio de Registro (Registry).** {#tabla-12}

| **`pom.xml` (Dependencias)**                                          | **`RegistryApplication.java` (Clase Principal)**                                              | **`application.yml` (Propiedades)**                                                                                                                                                  |
| :-------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `<artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>` | `@SpringBootApplication`<br>`@EnableEurekaServer`<br>`public class RegistryApplication {...}` | `server:`<br>&nbsp;&nbsp;`port: 8761`<br>`eureka:`<br>&nbsp;&nbsp;`client:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`registerWithEureka: false`<br>&nbsp;&nbsp;&nbsp;&nbsp;`fetchRegistry: false` |

_Fuente: Extracto del código fuente._

##### **Tabla 13: Detalles de Implementación del Microservicio de Puerta de Enlace (Gateway).** {#tabla-13}

| **`pom.xml` (Dependencias)**                                                                                                     | **`GatewayApplication.java` (Clase Principal)**                                              | **`application.yml` (Propiedades)**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| :------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `<artifactId>spring-cloud-starter-gateway</artifactId>`<br>`<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>` | `@SpringBootApplication`<br>`@EnableEurekaClient`<br>`public class GatewayApplication {...}` | `spring:`<br>&nbsp;&nbsp;`application:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`name: GATEWAY`<br>&nbsp;&nbsp;`cloud:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`gateway:`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`routes:`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- id: enaco`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`uri: lb://ENACO`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`predicates:`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- Path=/**` |

_Fuente: Extracto del código fuente._

##### **Tabla 14: Detalles de Implementación del Microservicio Proxy.** {#tabla-14}

| **`pom.xml` (Dependencias)**                                                                                                       | **`ProxyApplication.java` (Clase Principal)**                                                                       | **`Proxy.java` (Cliente Feign)**                                                                                                                                                                  |
| :--------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `<artifactId>spring-cloud-starter-openfeign</artifactId>`<br>`<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>` | `@SpringBootApplication`<br>`@EnableFeignClients`<br>`@EnableEurekaClient`<br>`public class ProxyApplication {...}` | `@FeignClient(name = "GATEWAY", url = "http://localhost:8080")`<br>`public interface Proxy {`<br>&nbsp;&nbsp;`@RequestMapping(...)`<br>&nbsp;&nbsp;`ResumenCompraOk getResumenCompra(...)`<br>`}` |

_Fuente: Extracto del código fuente._

##### **Tabla 15: Detalles de Implementación del Microservicio ENACO.** {#tabla-15}

| **`pom.xml` (Dependencias)**                                                                                                                                               | **`DataSourceConfig.java` (Configuración Clave)**                                                                                                                                                                                            | **`application.yml` (Propiedades)**                                                                                       |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| `<artifactId>spring-boot-starter-data-jdbc</artifactId>`<br>`<artifactId>mssql-jdbc</artifactId>`<br>`<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>` | `public class DataSourceConfig {`<br>&nbsp;&nbsp;`@Bean`<br>&nbsp;&nbsp;`public DataSource getDataSource(...) {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`MyRoutingDataSource ds = ...`<br>&nbsp;&nbsp;&nbsp;&nbsp;`return ds;`<br>&nbsp;&nbsp;`}`<br>`}` | `spring:`<br>&nbsp;&nbsp;`application:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`name: ENACO`<br>`server:`<br>&nbsp;&nbsp;`port: 8081` |

_Fuente: Extracto del código fuente._

El despliegue de todas las instancias de los microservicios se verificó a través del dashboard del servidor Eureka, como se evidencia en la [Figura F.6](#figura-f6) del anexo.

**_DataSourceConfig.java_**

```java
package com.app.config;
import java.sql.SQLException;...
@Configuration
@EnableAutoConfiguration(exclude = { //
  DataSourceAutoConfiguration.class, //
  DataSourceTransactionManagerAutoConfiguration.class })

public class DataSourceConfig implements WebMvcConfigurer {
 @Override
 public void addInterceptors(InterceptorRegistry registry) {
  registry.addInterceptor(new DataSourceInterceptor())//
    .addPathPatterns("/021000/*", "/022000/*", "/023000/*", "/024000/*", "/025000/*", "/026000/*", "/027000/*");
 }

 @Autowired
 @Bean(name = "dataSource")
 public DataSource getDataSource(DataSource dataSourceJuliaca, DataSource dataSourceAyaviri,
   DataSource dataSourceAzangaro, DataSource dataSourceJuli, DataSource dataSourceSandia, DataSource dataSourceArequipa,
   DataSource dataSourcePuno) {

  MyRoutingDataSource dataSource = new MyRoutingDataSource();
  dataSource.initDataSources(dataSourceJuliaca, dataSourceAyaviri, dataSourceAzangaro, dataSourceJuli, dataSourceSandia,
    dataSourceArequipa, dataSourcePuno);
  return dataSource;
 }

 @Bean(name = "dataSourceJuliaca")
 public DataSource dataSourceJuliaca() throws SQLException {
  return DataSourceBuilder.create().driverClassName("com.microsoft.sqlserver.jdbc.SQLServerDriver")
    .url("jdbc:sqlserver://localhost:1433 ;databaseName=JULIACA").username("sa").password("juliaca").build();
 }

 @Bean(name = "dataSourceAyaviri")
 public DataSource datasourceAyaviri() throws SQLException {
  return DataSourceBuilder.create().driverClassName("com.microsoft.sqlserver.jdbc.SQLServerDriver")
    .url("jdbc:sqlserver://localhost:1434 ;databaseName=AYAVIRI").username("sa").password("ayaviri").build();
 }

 @Bean(name = "dataSourceAzangaro")
 public DataSource dataSourceAzangaro() throws SQLException {
  return DataSourceBuilder.create().driverClassName("com.microsoft.sqlserver.jdbc.SQLServerDriver")
    .url("jdbc:sqlserver://localhost:1435 ;databaseName=AZANGARO").username("sa").password("azangaro").build();
 }

 @Bean(name = "dataSourceJuli")
 public DataSource dataSourceJuli() throws SQLException {
  return DataSourceBuilder.create().driverClassName("com.microsoft.sqlserver.jdbc.SQLServerDriver")
    .url("jdbc:sqlserver://localhost:1436 ;databaseName=JULI").username("sa").password("juli").build();
 }

 @Bean(name = "dataSourceSandia")
 public DataSource dataSourceSandia() throws SQLException {
  return DataSourceBuilder.create().driverClassName("com.microsoft.sqlserver.jdbc.SQLServerDriver")
    .url("jdbc:sqlserver://localhost:1437 ;databaseName=SANDIA").username("sa").password("sandia").build();
 }

 @Bean(name = "dataSourceArequipa")
 public DataSource dataSourceArequipa() throws SQLException {
  return DataSourceBuilder.create().driverClassName("com.microsoft.sqlserver.jdbc.SQLServerDriver")
    .url("jdbc:sqlserver://localhost:1438 ;databaseName=AREQUIPA").username("sa").password("arequipa").build();
 }

 @Bean(name = "dataSourcePuno")
 public DataSource dataSourcePuno() throws SQLException {
  return DataSourceBuilder.create().driverClassName("com.microsoft.sqlserver.jdbc.SQLServerDriver")
    .url("jdbc:sqlserver://localhost:1439 ;databaseName=PUNO").username("sa").password("puno").build();
 }

 @Autowired
 @Bean(name = "transactionManager")
 public DataSourceTransactionManager getTransactionManager(DataSource dataSource) {
  DataSourceTransactionManager txManager = new DataSourceTransactionManager();
  txManager.setDataSource(dataSource);
  return txManager;
 }
}
```

**_MyRoutingDataSource.java_**

```java
package com.app.config;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import org.springframework.web.servlet.AsyncHandlerInterceptor;

public class DataSourceInterceptor implements AsyncHandlerInterceptor {
 @Override
 public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
  String contextPath = request.getServletContext().getContextPath();
  String prefixJuliaca = contextPath + "/021000";
  String prefixAyaviri = contextPath + "/022000";
  String prefixAzangaro = contextPath + "/023000";
  String prefixJuli = contextPath + "/024000";
  String prefixSandia = contextPath + "/025000";
  String prefixArequipa = contextPath + "/026000";
  String prefixPuno = contextPath + "/027000";

  String uri = request.getRequestURI();
  if (uri.startsWith(prefixJuliaca)) {
   request.setAttribute("keyDS", "1433");
  } else if (uri.startsWith(prefixAyaviri)) {
   request.setAttribute("keyDS", "1434");
  } else if (uri.startsWith(prefixAzangaro)) {
   request.setAttribute("keyDS", "1435");
  } else if (uri.startsWith(prefixJuli)) {
   request.setAttribute("keyDS", "1436");
  } else if (uri.startsWith(prefixSandia)) {
   request.setAttribute("keyDS", "1437");
  } else if (uri.startsWith(prefixArequipa)) {
   request.setAttribute("keyDS", "1438");
  } else if (uri.startsWith(prefixPuno)) {
   request.setAttribute("keyDS", "1439");
  }
  return true;
 }
}
```

**_DataSourceInterceptor.java_**

```java
package com.app.config;

import java.util.HashMap;
import java.util.Map;
import javax.servlet.http.HttpServletRequest;
import javax.sql.DataSource;
import org.springframework.jdbc.datasource.lookup.AbstractRoutingDataSource;
import org.springframework.web.context.request.RequestContextHolder;
import org.springframework.web.context.request.ServletRequestAttributes;

public class MyRoutingDataSource extends AbstractRoutingDataSource {
 @Override
 public Object determineCurrentLookupKey() {
  HttpServletRequest request = ((ServletRequestAttributes) RequestContextHolder.getRequestAttributes()).getRequest();
  String keyDS = (String) request.getAttribute("keyDS");
  return keyDS;
 }

 public void initDataSources(DataSource dataSourceJuliaca, DataSource dataSourceAyaviri, DataSource dataSourceAzangaro,
   DataSource dataSourceJuli, DataSource dataSourceSandia, DataSource dataSourceArequipa, DataSource dataSourcePuno) {
  Map<Object, Object> dsMap = new HashMap<Object, Object>();
  dsMap.put("1433", dataSourceJuliaca);
  dsMap.put("1434", dataSourceAyaviri);
  dsMap.put("1435", dataSourceAzangaro);
  dsMap.put("1436", dataSourceJuli);
  dsMap.put("1437", dataSourceSandia);
  dsMap.put("1438", dataSourceArequipa);
  dsMap.put("1439", dataSourcePuno);
  this.setTargetDataSources(dsMap);
 }
}
```

- En la clase DataSourceInterceptor.java se detallan las implementaciones realizadas para interceptar todas las peticiones HTTP al microservicio ENACO retornando la cadena de la URL que fue interceptada.
- La clase MyRoutingDataSource.java comprueba si la URL interceptada cumple con el identificador de recursos uniforme (URI) de alguna de las unidades operativas de ENACO S.A. -Agencia Juliaca. Este proceso se ilustra en la [Figura 9](#fig9-datasource-routing), retornando true si se cumple la condición de lo contrario termina la solicitud HTTP devolviendo un error. En la clase DataSourceConfig.java se detallan las implementaciones necesarias para realizar las configuraciones de conexión a la base de datos MSSQL-Server, siempre y cuando MyRoutingDataSource.java retorne true, se configuran los valores necesarios para establecer la conexión según la unidad operativa que haya realizado la petición HTTP.

#### **Figura 9: Esquema de intercepción y enrutamiento del DataSource en el microservicio ENACO** {#fig9-datasource-routing}

![Esquema de intercepción y enrutamiento del DataSource en el microservicio ENACO](media/fig9-datasource-routing.png)<br>
_Fuente: Elaboración propia._

### **4.1.4. Implementación del Prototipo Monolítico de Referencia (O.E. 4)**

<a id="4-1-4-implementación-del-prototipo-monolítico-de-referencia-oe-4"></a>

Para establecer una base de comparación justa y científicamente válida, se implementó una aplicación web monolítica que encapsula toda la lógica de negocio en un único artefacto desplegable (`.jar`).

#### **Diseño Arquitectónico Monolítico**

La [Figura 10](#fig10-arq-monolitica-referencia) muestra el diseño de la aplicación monolítica. A diferencia del modelo distribuido, todos los componentes (interfaz de usuario, lógica de negocio y acceso a datos) residen en un solo proceso. Este único proceso se conecta a una base de datos centralizada que consolida la información de todas las agencias, simulando el enfoque tradicional de desarrollo.

#### **Figura 10: Arquitectura monolítica de referencia para los procesos comerciales de Enaco S.A.** {#fig10-arq-monolitica-referencia}

![Arquitectura monolítica de referencia para los procesos comerciales de Enaco S.A.](media/fig10-arq-monolitica-referencia.png)<b>
_Fuente: Elaboración propia._

#### **Implementación Monolítica**

La aplicación se desarrolló utilizando Spring Boot, unificando todos los controladores, servicios y repositorios de datos de un único proyecto Maven. El frontend, también basado en Angular, se sirvió como contenido estático desde la misma aplicación. Esta versión monolítica fue desplegada en el mismo servidor de pruebas ([Tabla C.1](#tabla-c1)) para mantener una paridad de condiciones en la evaluación comparativa.

### **4.1.5. Evaluación Comparativa de Indicadores Clave (O.E. 5)**

<a id="4-1-5-evaluación-comparativa-de-indicadores-clave-oe-5"></a>

El núcleo de la validación experimental consistió en la ejecución de pruebas de carga y estrés sobre ambas arquitecturas implementadas. Las pruebas se realizaron en el servidor de producción de [ENACO S.A.](#acronimo-enaco) (ver especificaciones en [Tabla C.1](#tabla-c1)) utilizando Apache JMeter. Se configuró un plan de pruebas para simular 9 usuarios concurrentes que incrementaban su carga hasta alcanzar un total de 63 peticiones por segundo, manteniendo esa carga máxima durante 1 minuto. A continuación, se presentan los resultados comparativos para los tres indicadores clave.

#### **4.1.5.1. Tiempo de Respuesta**

El tiempo de respuesta mide la latencia promedio en milisegundos (ms) desde que se envía una petición hasta que se recibe una respuesta completa. La [Tabla 17](#tabla-17) y la [Figura 11](#fig11-comp-tiempo-respuesta) comparan este indicador para ambas arquitecturas a medida que aumenta la carga.

#### **Tabla 17: Comparativa de Tiempo de Respuesta: Microservicios vs. Monolítico** {#tabla-17}

| **Peticiones/segundo** | **Monolítico (ms)** | **Microservicios (ms)** | **% de Mejora** |
| :--------------------: | :-----------------: | :---------------------: | :-------------: |
|           7            |         382         |           188           |       51%       |
|           14           |         657         |           389           |       41%       |
|           21           |         919         |           532           |       42%       |
|           28           |        1,279        |           765           |       40%       |
|           35           |        1,639        |           882           |       46%       |
|           42           |        1,878        |          1,058          |       44%       |
|           49           |        2,194        |          1,104          |       50%       |
|           56           |        2,429        |          1,160          |       52%       |
|           63           |        3,235        |          1,277          |     **61%**     |

_Fuente: Elaboración propia a partir de los resultados de pruebas con Apache JMeter._

#### **Figura 11: Comparativa de tiempo de respuesta: Microservicios vs. Monolítico.** {#fig11-comp-tiempo-respuesta}

![Comparativa de tiempo de respuesta: Microservicios vs. Monolítico](media/fig11-comp-tiempo-respuesta.png)<b>
_Fuente: Elaboración propia._

#### **4.1.5.2. Disponibilidad**

La disponibilidad mide el porcentaje de solicitudes respondidas exitosamente sobre el total de peticiones enviadas. La [Tabla 18](#tabla-18) y la [Figura 12](#fig12-comp-disponibilidad) ilustran el comportamiento de este indicador bajo una carga creciente.

#### **Tabla 18: Comparativa de Disponibilidad: Microservicios vs. Monolítico** {#tabla-18}

| **Peticiones/segundo** | **Monolítico (%)** | **Microservicios (%)** | **Mejora Absoluta** |
| :--------------------: | :----------------: | :--------------------: | :-----------------: |
|           7            |        100%        |          100%          |         0%          |
|           14           |        88%         |          100%          |         12%         |
|           21           |        32%         |          100%          |         68%         |
|           28           |        27%         |          99%           |         72%         |
|           35           |        16%         |          97%           |         81%         |
|           42           |         9%         |          97%           |         88%         |
|           49           |         8%         |          89%           |         81%         |
|           56           |         8%         |          85%           |         77%         |
|           63           |         6%         |          70%           |       **64%**       |

_Fuente: Elaboración propia a partir de los resultados de pruebas con Apache JMeter._

#### **Figura 12: Comparativa de disponibilidad: Microservicios vs. Monolítico.** {#fig12-comp-disponibilidad}

![Gráfico comparativo de disponibilidad.](media/fig12-comp-disponibilidad.png)<br>
_Fuente: Elaboración propia._

#### **4.1.5.3. Rendimiento (Throughput)**

El rendimiento (o _throughput_) mide la cantidad total de peticiones exitosas que cada sistema fue capaz de procesar por minuto bajo diferentes niveles de carga. La [Tabla 19](#tabla-19) y la [Figura 13](#fig13-comp-rendimiento) presentan esta comparación.

#### **Tabla 19: Comparativa de Rendimiento: Microservicios vs. Monolítico** {#tabla-19}

| **Peticiones/segundo** | **Monolítico (pet/min)** | **Microservicios (pet/min)** | **% de Mejora** |
| :--------------------: | :----------------------: | :--------------------------: | :-------------: |
|           7            |          1,230           |            2,052             |     **67%**     |
|           14           |           894            |            2,842             |      218%       |
|           21           |           378            |            3,405             |      801%       |
|           28           |           265            |            3,485             |     1,215%      |
|           35           |           188            |            3,629             |     1,830%      |
|           42           |           250            |            3,645             |     1,358%      |
|           49           |           360            |            3,012             |      737%       |
|           56           |           176            |            2,674             |     1,419%      |
|           63           |           178            |            2,286             |   **1,184%**    |

_Fuente: Elaboración propia a partir de los resultados de pruebas con Apache JMeter._

#### **Figura 13: Comparativa de rendimiento (throughput): Microservicios vs. Monolítico.** {#fig13-comp-rendimiento}

![Gráfico comparativo de rendimiento.](media/fig13-comp-rendimiento.png)<br>
_Fuente: Elaboración propia._

## **4.2. Discusión de Resultados**

<a id="4-2-discusión-de-resultados"></a>

Los resultados cuantitativos obtenidos durante la investigación desarrollada entre agosto de 2023 y julio de 2025 demuestran de manera inequívoca la superioridad del modelo basado en arquitectura de microservicios sobre el enfoque monolítico para el caso de estudio de [ENACO S.A.](#acronimo-enaco). Los datos históricos del periodo 2012-2017 proporcionaron la base empírica necesaria para el diseño de las pruebas de carga realistas, mientras que los valores calculados de 39.33% de mejora promedio en pruebas de carga y 436.33% en pruebas de estrés confirman la hipótesis planteada. La discusión de estos hallazgos se estructura en torno a los indicadores clave y su relación con los antecedentes y el marco teórico establecido.

### **4.2.1. Análisis del Rendimiento y Tiempo de Respuesta**

<a id="4-2-1-análisis-del-rendimiento-y-tiempo-de-respuesta"></a>

La arquitectura de microservicios demostró una mejora de rendimiento sostenida y estadísticamente significativa durante todo el periodo de evaluación. Bajo una carga nominal y realista (7 peticiones/segundo), representativa de las condiciones operativas actuales de la Agencia Juliaca según los datos históricos analizados, el sistema de microservicios procesó un **67%** más de transacciones por minuto que su contraparte monolítica ([Tabla 19](#tabla-19)). Esta ventaja se magnificó exponencialmente bajo condiciones de estrés, alcanzando un pico de mejora del **1,184%** antes de que la disponibilidad comenzara a degradarse, evidenciando una escalabilidad horizontal superior. Simultáneamente, se observó una reducción del **61%** en el tiempo de respuesta en el punto máximo de estrés ([Tabla 17](#tabla-17)), validando empíricamente la capacidad del modelo propuesto para gestionar la concurrencia de manera más eficiente que el enfoque tradicional.

Este hallazgo es consistente con los antecedentes identificados en la revisión de literatura, aunque la magnitud de la mejora bajo condiciones de estrés es notablemente superior a estudios previos. Por ejemplo, [Ruiz (2020)](#ref-ruiz-2020) reportó un incremento del 195% en rendimiento en el contexto de la SUNAT, y [Ruelas (2018)](#ref-ruelas-2018) documentó un 194% de mejora en la Universidad Nacional del Altiplano. La diferencia significativa observada en esta investigación puede atribuirse al diseño arquitectónico específico de **múltiples instancias independientes por unidad de negocio**, una estrategia de escalabilidad horizontal que maximiza los beneficios de la arquitectura distribuida al aislar completamente la carga de trabajo de cada agencia, reduciendo los puntos de contención y mejorando la resiliencia del sistema.

### **4.2.2. Análisis de la Disponibilidad y Resiliencia del Sistema**

<a id="4-2-2-análisis-de-la-disponibilidad-y-resiliencia"></a>

La drástica degradación de la disponibilidad en la arquitectura monolítica (descendiendo hasta un 6% bajo condiciones de estrés máximo), en contraste con el 70% mantenido consistentemente por la arquitectura de microservicios ([Tabla 18](#tabla-18)), evidencia la resiliencia inherente y superior del modelo propuesto bajo condiciones adversas. Este comportamiento diferencial se fundamenta en el principio de _fault isolation_ o "aislamiento de fallos", característico de los sistemas distribuidos, donde un fallo o sobrecarga en una instancia específica de microservicio no compromete la totalidad del ecosistema de servicios. El [API](#acronimo-api) Gateway implementado con Spring Cloud Gateway y el Registro de Servicios (Eureka) continúan enrutando dinámicamente el tráfico hacia las instancias saludables disponibles, asegurando que la interrupción del servicio en una agencia específica no afecte operativamente a las demás unidades del negocio.

Este comportamiento de alta disponibilidad es de vital importancia estratégica para [ENACO S.A.](#acronimo-enaco), donde la continuidad operativa durante las transacciones comerciales diarias constituye un requisito no negociable para el funcionamiento del negocio y el cumplimiento de sus obligaciones como entidad estatal. Los resultados obtenidos validan empíricamente las ventajas teóricas de los microservicios documentadas en la literatura especializada y confirman su aplicabilidad práctica en el contexto específico del sector público peruano.

### **4.2.3. Implicaciones del Diseño Arquitectónico y la Metodología Aplicada**

<a id="4-2-3-implicaciones-del-diseño-y-la-metodología"></a>

La adopción de la metodología ágil SCRUM durante el desarrollo del periodo 2023-2025 demostró ser fundamental para gestionar exitosamente la complejidad inherente al desarrollo de sistemas distribuidos. Los artefactos metodológicos generados durante el análisis de requerimientos, incluyendo los diagramas de entidad-relación ([Figura 2](#fig2-diag-er-procesos-comerciales)) derivados del análisis de los datos históricos 2012-2017 y los casos de uso ([Figura 3](#fig3-casos-uso-procesos-comerciales)), fueron esenciales para definir apropiadamente los "límites contextuales" (_bounded contexts_) de cada microservicio, aspecto que [Chulca y Molina (2020)](#ref-chulca-2020) destacaron como crítico en su investigación metodológica.

La decisión de diseño de optar por una granularidad a nivel de módulo de negocio (Ventas, Compras, Inventario, Contabilidad) en lugar de una granularidad extrema a nivel de entidad individual, logró un equilibrio óptimo entre la cohesión funcional requerida y el desacoplamiento necesario para la escalabilidad horizontal, evitando la complejidad operativa excesiva de una granularidad demasiado fina, mientras maximizó los beneficios de performance y disponibilidad documentados en los resultados cuantitativos obtenidos.

## **4.3. Prueba de Hipótesis**

<a id="4-3-prueba-de-hipótesis"></a>

Para validar estadísticamente las diferencias observadas, se realizó una **Prueba T de Student para muestras independientes** utilizando el software IBM [SPSS](#acronimo-spss). Se compararon las medias de los indicadores de tiempo de respuesta, disponibilidad y rendimiento de ambas arquitecturas, con un nivel de significancia de **α = 0.05**.

### **4.3.1. Prueba de Hipótesis para el Tiempo de Respuesta**

<a id="4-3-1-prueba-de-hipótesis-para-el-tiempo-de-respuesta"></a>

- **Hipótesis Nula (H₀):** El tiempo de respuesta promedio de la arquitectura de microservicios es mayor o igual al de la arquitectura monolítica (μ_micro ≥ μ_mono).
- **Hipótesis Alterna (H₁):** El tiempo de respuesta promedio de la arquitectura de microservicios es menor que el de la arquitectura monolítica (μ_micro < μ_mono).

#### **Tabla 20: Prueba T de Student para Muestras Independientes (Tiempo de Respuesta).** {#tabla-20}

|                                    | **Prueba de Levene** |          | **Prueba t para la igualdad de medias** |        |                      |
| :--------------------------------- | :------------------: | :------- | :-------------------------------------: | :----- | :------------------: |
|                                    |        **F**         | **Sig.** |                  **t**                  | **gl** | **Sig. (bilateral)** |
| **Se asumen varianzas iguales**    |        5.333         | .035     |                  6.522                  | 16     |         .000         |
| **No se asumen varianzas iguales** |                      |          |                  6.522                  | 8.524  |         .000         |

_Fuente: Elaboración propia con datos de SPSS._

El análisis de la [Tabla 20](#tabla-20) muestra un valor **Sig. (bilateral) de .000**, que al ser menor que α (0.05), lleva al rechazo de la hipótesis nula.

**Conclusión de la Prueba:** Existe evidencia estadística suficiente para afirmar, con un 95% de confianza, que la arquitectura de microservicios **reduce significativamente el tiempo de respuesta** en comparación con la arquitectura monolítica.

### **4.3.2. Prueba de Hipótesis para la Disponibilidad**

<a id="4-3-2-prueba-de-hipótesis-para-la-disponibilidad"></a>

- **Hipótesis Nula (H₀):** La disponibilidad promedio de la arquitectura de microservicios es menor o igual a la de la arquitectura monolítica (μ_micro ≤ μ_mono).
- **Hipótesis Alterna (H₁):** La disponibilidad promedio de la arquitectura de microservicios es mayor que la de la arquitectura monolítica (μ_micro > μ_mono).

#### **Tabla 21: Prueba T de Student para Muestras Independientes (Disponibilidad).** {#tabla-21}

|                                    | **Prueba de Levene** |          | **Prueba t para la igualdad de medias** |        |                      |
| :--------------------------------- | :------------------: | :------- | :-------------------------------------: | :----- | :------------------: |
|                                    |        **F**         | **Sig.** |                  **t**                  | **gl** | **Sig. (bilateral)** |
| **Se asumen varianzas iguales**    |        5.059         | .044     |                 -12.237                 | 12     |         .000         |
| **No se asumen varianzas iguales** |                      |          |                 -12.237                 | 6.030  |         .000         |

_Fuente: Elaboración propia con datos de SPSS._

El análisis de la [Tabla 21](#tabla-21) muestra un valor **Sig. (bilateral) de .000**, que es menor que α (0.05). Por lo tanto, se rechaza la hipótesis nula.

**Conclusión de la Prueba:** Existe evidencia estadística suficiente para afirmar, con un 95% de confianza, que la arquitectura de microservicios **mejora significativamente la disponibilidad del sistema** en comparación con la arquitectura monolítica.

### **4.3.3. Prueba de Hipótesis para el Rendimiento**

<a id="4-3-3-prueba-de-hipótesis-para-el-rendimiento"></a>

- **Hipótesis Nula (H₀):** El rendimiento promedio (_throughput_) de la arquitectura de microservicios es menor o igual al de la arquitectura monolítica (μ_micro ≤ μ_mono).
- **Hipótesis Alterna (H₁):** El rendimiento promedio (_throughput_) de la arquitectura de microservicios es mayor que el de la arquitectura monolítica (μ_micro > μ_mono).

#### **Tabla 22: Prueba T de Student para Muestras Independientes (Rendimiento).** {#tabla-22}

|                                    | **Prueba de Levene** |          | **Prueba t para la igualdad de medias** |        |                      |
| :--------------------------------- | :------------------: | :------- | :-------------------------------------: | :----- | :------------------: |
|                                    |        **F**         | **Sig.** |                  **t**                  | **gl** | **Sig. (bilateral)** |
| **Se asumen varianzas iguales**    |        5.104         | .043     |                 -14.255                 | 12     |         .000         |
| **No se asumen varianzas iguales** |                      |          |                 -14.255                 | 6.028  |         .000         |

_Fuente: Elaboración propia con datos de SPSS._

El análisis de la [Tabla 22](#tabla-22) muestra un valor **Sig. (bilateral) de .000**, que es menor que α (0.05). En consecuencia, se rechaza la hipótesis nula.

**Conclusión de la Prueba:** Existe evidencia estadística suficiente para afirmar, con un 95% de confianza, que la arquitectura de microservicios **ofrece un rendimiento significativamente superior** en comparación con la arquitectura monolítica.

Al haberse aceptado las tres hipótesis específicas con una alta significancia estadística, se valida la **Hipótesis General** de la investigación.

# **V. CONCLUSIONES**

<a id="v-conclusiones"></a>

Con base en los resultados obtenidos durante la investigación desarrollada entre agosto de 2023 y julio de 2025, y la discusión presentada, se formulan las siguientes conclusiones, cada una respondiendo directamente a los objetivos específicos planteados:

1.  Se ha determinado y validado cuantitativamente que el modelo basado en arquitectura de microservicios, implementado con Spring Cloud durante el periodo de investigación, **mejora significativamente el funcionamiento de la aplicación web para los procesos comerciales de [ENACO S.A.](#acronimo-enaco)**. La evaluación comparativa basada en datos históricos del periodo 2012-2017 demostró una mejora promedio de 39.33% en pruebas de carga y 436.33% en pruebas de estrés en los indicadores de tiempo de respuesta, disponibilidad y rendimiento, con mejoras individuales mínimas garantizadas del **67%** en rendimiento bajo carga nominal, picos superiores al 1,000% bajo estrés, una reducción del **61%** en el tiempo de respuesta y un aumento del **64%** en la disponibilidad bajo carga máxima. **(Responde al [Objetivo General](#1-3-1-objetivo-general))**.

2.  Se identificaron exitosamente los requerimientos de software a través de un proceso exhaustivo de ingeniería inversa que combinó el análisis sistemático de la base de datos (49 entidades principales) y los formularios del sistema legado (15 formularios clave), fundamentado en los datos históricos de cinco años (2012-2017) de operaciones comerciales. La utilización de metodologías ágiles, específicamente SCRUM, junto con técnicas estructuradas de historias de usuario y tareas de ingeniería, **demostró ser un marco de trabajo eficaz para gestionar la complejidad inherente al desarrollo de un sistema distribuido**, permitiendo una clara definición del alcance funcional y una planificación iterativa que garantizó la trazabilidad entre los requerimientos del sistema legado y la nueva arquitectura propuesta. **(Responde al [Objetivo Específico 1](#1-3-2-objetivos-específicos))**.

3.  El diseño de la arquitectura de microservicios, desarrollado durante el periodo 2023-2025, concluyó que un enfoque de **granularidad a nivel de dominio de negocio**, en lugar de una granularidad por entidad individual, constituye la estrategia más efectiva para el contexto operativo y organizacional de [ENACO S.A.](#acronimo-enaco) Este diseño arquitectónico, que define un microservicio principal (`MS-ENACO`) con múltiples instancias independientes por unidad operativa, logra un equilibrio óptimo entre la cohesión funcional requerida y el desacoplamiento necesario para la escalabilidad horizontal, evitando la complejidad operativa excesiva de una granularidad demasiado fina, facilitando tanto la escalabilidad como el mantenimiento del sistema distribuido. **(Responde al [Objetivo Específico 2](#1-3-2-objetivos-específicos))**.

4.  La implementación exitosa del prototipo de microservicios durante el periodo de desarrollo demostró empíricamente que la descomposición estratégica del modelo de negocio **habilita efectivamente la independencia tecnológica y el despliegue autónomo de funcionalidades**. El uso integral del ecosistema Spring Cloud proveyó las herramientas tecnológicas necesarias para implementar eficientemente los patrones de sistemas distribuidos fundamentales (descubrimiento de servicios mediante Eureka, puerta de enlace mediante Spring Cloud Gateway), validando de manera concluyente la viabilidad técnica y operativa del modelo propuesto para la evolución tecnológica a largo plazo del sistema de información empresarial. **(Responde al [Objetivo Específico 3](#1-3-2-objetivos-específicos))**.

5.  La implementación de una aplicación monolítica de referencia funcionalmente equivalente constituyó una **decisión metodológica crucial que permitió una evaluación comparativa científicamente rigurosa y estadísticamente válida**. Este prototipo de control proporcionó una línea base sólida y cuantitativa, metodológicamente indispensable para sustentar objetivamente los resultados obtenidos y validar las hipótesis de la investigación con el rigor estadístico requerido por la comunidad científica, cumpliendo con los estándares de investigación experimental aplicada. **(Responde al [Objetivo Específico 4](#1-3-2-objetivos-específicos))**.

6.  La evaluación comparativa exhaustiva, ejecutada mediante pruebas de carga y estrés controladas utilizando Apache JMeter y el posterior análisis estadístico mediante Pruebas T de Student, **validó de forma estadísticamente irrefutable las tres hipótesis específicas planteadas**. Se confirmó con un 95% de confianza estadística que la aplicación implementada con arquitectura de microservicios es significativamente superior en los tres indicadores críticos de rendimiento (tiempo de respuesta, disponibilidad y rendimiento) en comparación con su contraparte monolítica, estableciendo evidencia empírica sólida para la adopción de esta arquitectura en contextos similares. **(Responde al [Objetivo Específico 5](#1-3-2-objetivos-específicos))**.

7.  La investigación desarrollada entre agosto de 2023 y julio de 2025 establece un **precedente metodológico y técnico replicable** para futuras iniciativas de modernización tecnológica en el sector público peruano, demostrando que la migración desde arquitecturas monolíticas heredadas hacia modelos de microservicios constituye una estrategia viable, técnicamente sólida y con beneficios cuantitativamente demostrables para mejorar la eficiencia operativa de los sistemas de información gubernamentales.

# **VI. RECOMENDACIONES**

<a id="vi-recomendaciones"></a>

Basado en las conclusiones de esta investigación desarrollada entre agosto de 2023 y julio de 2025, y considerando los hallazgos cuantitativos obtenidos mediante el análisis de datos históricos del periodo 2012-2017, se proponen las siguientes recomendaciones estratégicas, técnicas y para futuras investigaciones:

## **6.1. Recomendaciones Estratégicas para ENACO S.A.**

<a id="6-1-recomendaciones-estratégicas-para-enaco-sa"></a>

1.  **Adoptar el Modelo de Microservicios Validado:** Se recomienda firmemente a la Gerencia de Tecnologías de la Información de [ENACO S.A.](#acronimo-enaco) **adoptar el modelo basado en microservicios como la arquitectura de referencia para la modernización integral de su [SIE](#acronimo-sie)**, considerando los resultados científicamente validados que demostraron mejoras promedio de 39.33% en pruebas de carga y 436.33% en pruebas de estrés. Se sugiere planificar una migración gradual y por fases durante un periodo de 24 meses, comenzando por los módulos de mayor criticidad y carga transaccional, como Ventas ([VEN](#acronimo-ven)) y Compras ([CMP](#acronimo-cmp)), siguiendo la metodología demostrada exitosa en esta investigación.

2.  **Establecer un Programa Integral de Capacitación Tecnológica:** La empresa debe **implementar un programa estratégico de capacitación para su equipo de TI** que incluya formación especializada en el ecosistema Spring (Boot y Cloud), patrones de diseño de microservicios, tecnologías de contenedores (Docker y Kubernetes), metodologías ágiles (SCRUM) y prácticas [DevOps](#acronimo-devops). Este programa debe ejecutarse en paralelo con la migración tecnológica para garantizar la sostenibilidad técnica y operativa del nuevo modelo a largo plazo, considerando las lecciones aprendidas durante el periodo de investigación 2023-2025.

## **6.2. Recomendaciones Técnicas Específicas**

<a id="6-2-recomendaciones-técnicas-específicas"></a>

3.  **Implementar un Stack Integral de Observabilidad y Monitoreo:** Para asegurar la correcta operación y el mantenimiento proactivo de un sistema distribuido en producción, es crucial implementar un stack integral de observabilidad que complemente las capacidades básicas validadas en esta investigación. Se recomienda utilizar herramientas consolidadas como el **stack ELK (Elasticsearch, Logstash, Kibana)** para el registro centralizado y análisis de logs, **Prometheus y Grafana** para el monitoreo de métricas de rendimiento en tiempo real con alertas automatizadas, y **Zipkin o Jaeger** para la trazabilidad distribuida de las transacciones entre microservicios, permitiendo el diagnóstico eficiente de problemas de rendimiento.

4.  **Avanzar en Estrategias Avanzadas de Resiliencia:** Aunque se implementaron y validadon patrones básicos de resiliencia (descubrimiento de servicios, balanceo de carga) durante la investigación, se recomienda incorporar patrones más avanzados para mejorar significativamente la tolerancia a fallos del sistema productivo. Esto incluye la implementación de **Circuit Breakers** (utilizando librerías como Resilience4j) para prevenir fallos en cascada, **Bulkheads** para aislar recursos críticos por servicio, estrategias de reintento (_retry_) con _exponential backoff_ en la comunicación entre servicios, y la implementación de **Health Checks** automatizados para verificación continua del estado de los microservicios.

## **6.3. Recomendaciones para Futuras Investigaciones**

<a id="6-3-recomendaciones-para-futuras-investigaciones"></a>

5.  **Replicar la Metodología en Otras Entidades Públicas Peruanas:** Se recomienda **extender y replicar la metodología de evaluación comparativa** desarrollada y validada en esta investigación a otras empresas públicas peruanas con sistemas transaccionales heredados y problemáticas similares a las identificadas en [ENACO S.A.](#acronimo-enaco) Esta replicación permitirá validar la generalización de los beneficios cuantitativos identificados (39.33% y 436.33% de mejora promedio) y consolidar un caso de negocio sólido y estadísticamente robusto para justificar inversiones en modernización tecnológica a nivel del Estado peruano, contribuyendo al desarrollo de políticas públicas de transformación digital.

6.  **Desarrollar Investigaciones de Optimización por Dominio de Negocio:** Se sugiere desarrollar investigaciones complementarias que evalúen optimizaciones específicas de microservicios por dominio de negocio en contextos gubernamentales similares, extendiendo los hallazgos de esta investigación. Esto podría incluir estudios sobre el uso de **bases de datos NoSQL** para casos de uso específicos (catálogos de productos, auditoría de transacciones), estrategias de **caching distribuido** (implementando Redis o Hazelcast) para reducir significativamente la latencia de consultas frecuentes, y la implementación de **patrones de comunicación asíncrona** (utilizando Apache Kafka o RabbitMQ) para mejorar el desacoplamiento temporal y la escalabilidad del sistema, evaluando su impacto cuantitativo en indicadores de rendimiento similares a los medidos en esta investigación.

# **VII. REFERENCIAS**

<a id="referencias"></a>

<a id="ref-aws-2023"></a>
Amazon Web Services, Inc. (2023). _¿Qué son los microservicios?_ Amazon. [https://aws.amazon.com/es/microservices/](https://aws.amazon.com/es/microservices/)

<a id="ref-apache-2023a"></a>
Apache Software Foundation. (2023a). _Apache JMeter_. [https://jmeter.apache.org/](https://jmeter.apache.org/)

<a id="ref-apache-2023b"></a>
Apache Software Foundation. (2023b). _Welcome to Apache Maven_. [https://maven.apache.org/](https://maven.apache.org/)

<a id="ref-atlassian-2023"></a>
Atlassian. (2023a). _Historias de usuario con ejemplos y plantillas_. [https://www.atlassian.com/es/agile/project-management/user-stories](https://www.atlassian.com/es/agile/project-management/user-stories)

<a id="ref-atlassian-2023-stress"></a>
Atlassian. (2023b). _Pruebas de carga frente a pruebas de estrés_. [https://www.atlassian.com/es/continuous-delivery/software-testing/load-testing-vs-stress-testing](https://www.atlassian.com/es/continuous-delivery/software-testing/load-testing-vs-stress-testing)

<a id="ref-baeldung-2023"></a>
Baeldung. (2023). _Intro to Spring Cloud Netflix - Eureka_. [https://www.baeldung.com/spring-cloud-netflix-eureka](https://www.baeldung.com/spring-cloud-netflix-eureka)

<a id="ref-chulca-2020"></a>
Chulca, C. A., & Molina, R. P. (2020). _Migración hacia una arquitectura basada en microservicios del sistema de gestión centralizada de laboratorios de la DGIP_ \[Tesis de pregrado, Escuela Politécnica Nacional\]. Repositorio Digital de la EPN. [http://bibdigital.epn.edu.ec/handle/15000/20834](http://bibdigital.epn.edu.ec/handle/15000/20834)

<a id="ref-flores-2020"></a>
Flores, J. D. (2020). _Estudio de una arquitectura de microservicios mediante Spring Cloud para el desarrollo del módulo de registro y seguimiento médico de los deportistas en la Federación Deportiva de Imbabura_ \[Tesis de pregrado, Universidad Técnica del Norte\]. Repositorio Institucional UTN. [http://repositorio.utn.edu.ec/handle/123456789/10445](http://repositorio.utn.edu.ec/handle/123456789/10445)

<a id="ref-google-2023"></a>
Google. (2023). _Angular_. Angular.io. [https://angular.io/](https://angular.io/)

<a id="ref-moreno-2022"></a>
Moreno, S. D. (2022). _Modelo de evolución arquitectónica de monolito a microservicios para el sistema de información ISys de la Dirección Nacional de Admisiones de la Universidad Nacional de Colombia_ \[Tesis de maestría, Universidad Nacional de Colombia\]. Repositorio Institucional UNAL. [https://repositorio.unal.edu.co/handle/unal/81788](https://repositorio.unal.edu.co/handle/unal/81788)

<a id="ref-mozilla-2023"></a>
Mozilla Developer Network. (2023). _Aplicaciones web progresivas (PWA)_. [https://developer.mozilla.org/es/docs/Web/Progressive_web_apps](https://developer.mozilla.org/es/docs/Web/Progressive_web_apps)

<a id="ref-oracle-2023"></a>
Oracle. (2023). _¿Qué es Java?_. [https://www.java.com/es/about/](https://www.java.com/es/about/)

<a id="ref-spring-2023a"></a>
Pivotal Software, Inc. (2023a). _Spring Boot_. Spring.io. [https://spring.io/projects/spring-boot](https://spring.io/projects/spring-boot)

<a id="ref-spring-2023b"></a>
Pivotal Software, Inc. (2023b). _Spring Cloud_. Spring.io. [https://spring.io/projects/spring-cloud](https://spring.io/projects/spring-cloud)

<a id="ref-redhat-2021"></a>
Red Hat, Inc. (2021). _Modernizar Gradualmente las Aplicaciones del Sector Público_. Red Hat.

<a id="ref-redhat-2023a"></a>
Red Hat, Inc. (2023a). _¿Qué es la arquitectura de las aplicaciones?_. [https://www.redhat.com/es/topics/cloud-native-apps/what-is-an-application-architecture](https://www.redhat.com/es/topics/cloud-native-apps/what-is-an-application-architecture)

<a id="ref-redhat-2023b"></a>
Red Hat, Inc. (2023b). _¿Qué son las API?_. [https://www.redhat.com/es/topics/api/what-are-application-programming-interfaces](https://www.redhat.com/es/topics/api/what-are-application-programming-interfaces)

<a id="ref-redhat-2023c"></a>
Red Hat, Inc. (2023c). _¿Qué es una API de REST?_. [https://www.redhat.com/es/topics/api/what-is-a-rest-api](https://www.redhat.com/es/topics/api/what-is-a-rest-api)

<a id="ref-ruelas-2018"></a>
Ruelas, D. A. (2018). Modelo de composición de microservicios para la implementación de una aplicación web de comercio electrónico utilizando Kubernetes. _Revista de Investigaciones de la Escuela de Posgrado, 7_(3), 728-737. [https://doi.org/10.26788/riepg.v7i3.371](https://doi.org/10.26788/riepg.v7i3.371)

<a id="ref-ruiz-2020"></a>
Ruiz, P. V. (2020). _Modelo Emergente para el desarrollo de sistemas informáticos eficientes, utilizando una arquitectura de microservicios en SUNAT - División de desarrollo de software aduanero_ \[Tesis de maestría, Universidad Nacional del Centro del Perú\]. Repositorio Institucional UNCP. [https://hdl.handle.net/20.500.12894/6618](https://hdl.handle.net/20.500.12894/6618)

# **ANEXOS**

<a id="anexos"></a>

## **Anexo A: Ingeniería Inversa del Sistema Legado**

<a id="anexo-a-ingenieria-inversa-del-sistema-legado"></a>

Este anexo detalla la estructura completa de la base de datos y los formularios de la aplicación de escritorio original que sirvieron como base para la identificación de requerimientos.

#### **Figura A.1: Diagrama entidad-relación del módulo de Mantenimiento General (MGE).** {#fig-a1-diag-er-mge}

![Diagrama ER MGE](media/fig-a1-diag-er-mge.png)<br>
_Fuente: Elaboración propia a partir del análisis del sistema SIE._

#### **Figura A.2: Diagrama entidad-relación del subsistema de Compras (CMP).** {#fig-a2-diag-er-cmp}

![Diagrama ER CMP](media/fig-a2-diag-er-cmp.png)<br>
_Fuente: Elaboración propia a partir del análisis del sistema SIE._

#### **Figura A.3: Diagrama entidad-relación del subsistema de Inventario (INV).** {#fig-a3-diag-er-inv}

![Diagrama ER INV](media/fig-a3-diag-er-inv.png)<br>
_Fuente: Elaboración propia a partir del análisis del sistema SIE._

#### **Figura A.4: Diagrama entidad-relación del subsistema de Contabilidad (CON).** {#fig-a4-diag-er-con}

![Diagrama ER CON](media/fig-a4-diag-er-con.png)<br>
_Fuente: Elaboración propia a partir del análisis del sistema SIE._

#### **Figura A.5: Diagrama entidad-relación del subsistema de Ventas (VEN).** {#fig-a5-diag-er-ven}

![Diagrama ER VEN](media/fig-a5-diag-er-ven.png)<br>
_Fuente: Elaboración propia a partir del análisis del sistema SIE._

#### **Formularios Visual FoxPro de Referencia**

#### **Figura A.6: Formulario Visual FoxPro: `clafrmclaveacceso`.** {#fig-a6-form-clafrmclaveacceso}

![Formulario clafrmclaveacceso](media/fig-a6-form-clafrmclaveacceso.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.7: Formulario Visual FoxPro: `clafrmuniopfecha`.** {#fig-a7-form-clafrmuniopfecha}

![Formulario clafrmuniopfecha](media/fig-a7-form-clafrmuniopfecha.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.8: Formulario Visual FoxPro: `claformainicio`.** {#fig-a8-form-claformainicio}

![Formulario claformainicio](media/fig-a8-form-claformainicio.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.9: Formulario Visual FoxPro: `frmven_movicompventa.scx`.** {#fig-a9-form-frmven-movicompventa}

![Formulario frmven_movicompventa.scx](media/fig-a9-form-frmven-movicompventa.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.10: Formulario Visual FoxPro: `frmven_actualizafecha.scx`.** {#fig-a10-form-frmven-actualizafecha}

![Formulario frmven_actualizafecha.scx](media/fig-a10-form-frmven-actualizafecha.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.11: Formulario Visual FoxPro: `frmven_resuventas.scx`.** {#fig-a11-form-frmven-resuventas}

![Formulario frmven_resuventas.scx](media/fig-a11-form-frmven-resuventas.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.12: Formulario Visual FoxPro: `frmven_repplaniventa.scx`.** {#fig-a12-form-frmven-repplaniventa}

![Formulario frmven_repplaniventa.scx](media/fig-a12-form-frmven-repplaniventa.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.13: Formulario Visual FoxPro: `frmcmp_movicompcompra.scx`.** {#fig-a13-form-frmcmp-movicompcompra}

![Formulario frmcmp-movicompcompra.scx](media/fig-a13-form-frmcmp-movicompcompra.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.14: Formulario Visual FoxPro: `frmcmp_actualizafecha.scx`.** {#fig-a14-form-frmcmp_actualizafecha}

![Formulario frmcmp_actualizafecha.scx](media/fig-a14-form-frmcmp_actualizafecha.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.15: Formulario Visual FoxPro: `frmcmp_resucompras.scx`.** {#fig-a15-form-frmcmp_resucompras}

![Formulario frmcmp_resucompras.scx](media/fig-a15-form-frmcmp_resucompras.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.16: Formulario Visual FoxPro: `frmcmp_repplanillacompra.scx`.** {#fig-a16-form-frmcmp_repplanillacompra}

![Formulario frmcmp_repplanillacompra.scx](media/fig-a16-form-frmcmp_repplanillacompra.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.17: Formulario Visual FoxPro: `frminv_movinventario.scx`.** {#fig-a17-form-frminv_movinventario}

![Formulario frminv_movinventario.scx](media/fig-a17-form-frminv_movinventario.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.18: Formulario Visual FoxPro: `frmcmp_movicompcompra.scx`.** {#fig-a18-form-frmcon_moviasientos}

![Formulario frmcon_moviasientos.scx](media/fig-a18-form-frmcon_moviasientos.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Figura A.19: Formulario Visual FoxPro: `frmcon_mantefileconta`.** {#fig-a19-form-frmcon_mantefileconta}

![Formulario frmcmp_movicompcompra.scx](media/fig-a19-form-frmcon_mantefileconta.png)<br>
_Fuente: Captura del sistema SIE de ENACO S.A._

#### **Tabla A.1: Entidades y Formularios Clave de los Procesos Comerciales.** {#tabla-a1}

| Área o Subsistema                              | N°  | Entidad (Tabla SQL Server) | Formulario o Clase (Visual FoxPro) |
| :--------------------------------------------- | :-: | :------------------------- | :--------------------------------- |
| Mantenimiento General ([MGE](#acronimo-mge))   |  1  | `MGE_Agencia`              | `Clafrmclaveacceso`                |
|                                                |  2  | `MGE_Annos`                | `Claformainicio`                   |
|                                                |  3  | `MGE_Sucursal`             | `clafrmuniopfecha`                 |
|                                                |  4  | `MGE_UnidadOperativa`      | `clafrmunidadopeserie`             |
|                                                |  5  | `MGE_UnidadOpeSerie`       |                                    |
|                                                |  6  | `MGE_Ubigeo`               |                                    |
|                                                |  7  | `MGE_File`                 |                                    |
|                                                |  8  | `MGE_Productos`            |                                    |
|                                                |  9  | `MGE_UnidMedida`           |                                    |
|                                                | 10  | `MGE_ProdUnidadOpera`      |                                    |
|                                                | 11  | `MGE_SaldoProdInicia`      |                                    |
|                                                | 12  | `MGE_Usuarios`             |                                    |
| Subsistema Ventas ([VEN](#acronimo-ven))       | 13  | `VEN_Comerciante`          | `frmven_movicompventa.scx`         |
|                                                | 14  | `VEN_DocumComerciant`      | `frmven_actualizafecha.scx`        |
|                                                | 15  | `VEN_ComprobanVenta`       | `frmven_resuventas.scx`            |
|                                                | 16  | `VEN_CtasAsientVenta`      | `frmven_repplaniventa.scx`         |
|                                                | 17  | `VEN_ItemComproVenta`      |                                    |
|                                                | 18  | `VEN_PlanillaVenta`        |                                    |
|                                                | 19  | `VEN_ProductoVenta`        |                                    |
|                                                | 20  | `VEN_TipoComerciante`      |                                    |
|                                                | 21  | `VEN_TipoSalida`           |                                    |
| Subsistema Compras ([CMP](#acronimo-cmp))      | 22  | `CMP_ComprobanCompra`      | `frmcmp_movicompcompra.scx`        |
|                                                | 23  | `CMP_CtasAsienCompra`      | `frmcmp_actualizafecha.scx`        |
|                                                | 24  | `CMP_DocumProductor`       | `frmcmp_repplanillacompra.scx`     |
|                                                | 25  | `CMP_ItemCompCMP`          | `frmcmp_resucompras.scx`           |
|                                                | 26  | `CMP_PlanillaCompra`       |                                    |
|                                                | 27  | `CMP_PrecioCompra`         |                                    |
|                                                | 28  | `CMP_Productor`            |                                    |
|                                                | 29  | `CMP_RepresProductor`      |                                    |
| Subsistema Contabilidad ([CON](#acronimo-con)) | 30  | `CON_Asiento`              | `frmcon_moviasientos.scx`          |
|                                                | 31  | `CON_FileContable`         | `frmcon_mantefileconta.scx`        |
|                                                | 32  | `CON_ItemAsiento`          |                                    |
|                                                | 33  | `CON_NumAsiento`           |                                    |
|                                                | 34  | `CON_NumComprobante`       |                                    |
|                                                | 35  | `CON_OrigenAsiento`        |                                    |
|                                                | 36  | `CON_PlanContable`         |                                    |
|                                                | 37  | `CON_Subdiario`            |                                    |
|                                                | 38  | `CON_TipoComprobante`      |                                    |
| Subsistema Inventario ([INV](#acronimo-inv))   | 39  | `INV_CtaTipoTransac`       | `frminv_movinventario.scx`         |
|                                                | 40  | `INV_GuiaDiaria`           |                                    |
|                                                | 41  | `INV_ItemMovimiento`       |                                    |
|                                                | 42  | `INV_ItemTipoTransac`      |                                    |
|                                                | 43  | `INV_Movimiento`           |                                    |
|                                                | 44  | `INV_NumMovimiento`        |                                    |
|                                                | 45  | `INV_NumTipoDocument`      |                                    |
|                                                | 46  | `INV_TipoDocumento`        |                                    |
|                                                | 47  | `INV_TipoTransaccion`      |                                    |
|                                                | 48  | `INV_Transportista`        |                                    |
|                                                | 49  | `INV_VehicTransport`       |                                    |

_Fuente: Elaboración propia a partir del análisis del sistema SIE._

## **Anexo B: Definición de Historias de Usuario y Tareas de Ingeniería**

<a id="anexo-b-definicion-de-historias-de-usuario-y-tareas-de-ingenieria"></a>

Este anexo desglosa los requerimientos funcionales del sistema en el formato de Historias de Usuario y Tareas de Ingeniería.

### **B.1 Módulo: Mantenimiento General**

**HU01: Ingreso y Configuración de Sesión**

- **Como** un usuario comercial,
- **Quiero** acceder a la aplicación y configurar mi sesión de trabajo (agencia, fecha),
- **Para** poder iniciar mis operaciones comerciales de manera segura y contextualizada.

| Tarea | Nombre de la Tarea                 | Puntos (días) | Fechas   | Descripción / Formulario Base                                                                                 |
| :---- | :--------------------------------- | :-----------: | :------- | :------------------------------------------------------------------------------------------------------------ |
| T01   | Ingreso al sistema                 |       1       | 04/01/24 | Implementar la lógica de autenticación de usuarios. **Base:** `Clafrmclaveacceso`                             |
| T02   | Establecer fecha y área de Trabajo |       1       | 05/01/24 | Desarrollar la interfaz para seleccionar la unidad operativa y fecha de trabajo. **Base:** `Clafrmuniopfecha` |

**HU02: Gestión de Datos Maestros**

- **Como** un usuario comercial,
- **Quiero** realizar el mantenimiento de los datos maestros del sistema,
- **Para** asegurar que la información base para las operaciones (años, saldos, numeraciones) esté actualizada y sea correcta.

| Tarea | Nombre de la Tarea | Puntos (días) | Fechas              | Descripción / Formulario Base                                                                                                                  |
| :---- | :----------------- | :-----------: | :------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| T03   | Inicio maestro     |       7       | 06/01/24 - 12/01/24 | Crear las funcionalidades para el mantenimiento de años, saldos iniciales, numeración de inventario y contabilidad. **Base:** `claformainicio` |

### **B.2 Módulo: Ventas**

**HU03: Gestión de Comprobantes de Venta**

- **Como** un usuario comercial,
- **Quiero** realizar el mantenimiento de los comprobantes de venta,
- **Para** poder generar, listar y modificar ventas a los comerciantes empadronados.

| Tarea | Nombre de la Tarea                  | Puntos (días) | Fechas              | Descripción / Formulario Base                                                                                              |
| :---- | :---------------------------------- | :-----------: | :------------------ | :------------------------------------------------------------------------------------------------------------------------- |
| T04   | Mantenimiento comprobantes de venta |       7       | 13/01/24 - 19/01/24 | Desarrollar la interfaz y lógica para crear, leer y actualizar comprobantes de venta. **Base:** `frmven_movicompventa.scx` |
| T05   | Mantenimiento fechas de venta       |       3       | 20/01/24 - 22/01/24 | Implementar la funcionalidad para la modificación de fechas en los comprobantes. **Base:** `frmven_actualizafecha.scx`     |

**HU04: Generación de Reportes de Venta**

- **Como** un usuario comercial,
- **Quiero** generar reportes de venta como planillas y resúmenes,
- **Para** verificar la cantidad de productos y los montos totales vendidos en periodos de tiempo determinados.

| Tarea | Nombre de la Tarea        | Puntos (días) | Fechas              | Descripción / Formulario Base                                                                                     |
| :---- | :------------------------ | :-----------: | :------------------ | :---------------------------------------------------------------------------------------------------------------- |
| T06   | Generar resumen de venta  |       3       | 23/01/24 - 25/01/24 | Implementar la generación del reporte de resumen de ventas. **Base:** `frmven_resuventas.scx`                     |
| T07   | Generar planilla de venta |       3       | 26/01/24 - 28/01/24 | Desarrollar la funcionalidad para generar la planilla consolidada de ventas. **Base:** `frmven_repplaniventa.scx` |

### **B.3 Módulo: Compras**

**HU05: Gestión de Comprobantes de Compra**

- **Como** un usuario comercial,
- **Quiero** generar y mantener las liquidaciones de compra,
- **Para** poder realizar el acopio de hoja de coca a los productores empadronados.

| Tarea | Nombre de la Tarea                   | Puntos (días) | Fechas              | Descripción / Formulario Base                                                                                          |
| :---- | :----------------------------------- | :-----------: | :------------------ | :--------------------------------------------------------------------------------------------------------------------- |
| T08   | Mantenimiento comprobantes de compra |       5       | 29/01/24 - 02/02/24 | Desarrollar la interfaz y lógica para las liquidaciones de compra. **Base:** `frmcmp_movicompcompra.scx`               |
| T09   | Mantenimiento fechas de compra       |       3       | 03/02/24 - 05/02/24 | Implementar la funcionalidad para la modificación de fechas en los comprobantes. **Base:** `frmcmp_actualizafecha.scx` |

**HU06: Generación de Reportes de Compra**

- **Como** un usuario comercial,
- **Quiero** generar reportes de compra como planillas y resúmenes,
- **Para** verificar la cantidad de hoja de coca acopiada y los montos totales de compra.

| Tarea | Nombre de la Tarea          | Puntos (días) | Fechas              | Descripción / Formulario Base                                                                                          |
| :---- | :-------------------------- | :-----------: | :------------------ | :--------------------------------------------------------------------------------------------------------------------- |
| T10   | Generar resumen de compras  |       3       | 06/02/24 - 08/02/24 | Implementar la generación del reporte de resumen de compras. **Base:** `frmcmp_resucompras.scx`                        |
| T11   | Generar planilla de compras |       3       | 09/02/24 - 11/02/24 | Desarrollar la funcionalidad para generar la planilla consolidada de compras. **Base:** `frmcmp_repplanillacompra.scx` |

### **B.4 Módulos: Inventario y Contabilidad**

**HU07: Gestión de Movimientos de Inventario**

- **Como** un usuario comercial,
- **Quiero** generar movimientos de inventario (guías de remisión y actas),
- **Para** poder realizar el registro formal de los ingresos y salidas de los productos.

| Tarea | Nombre de la Tarea                      | Puntos (días) | Fechas              | Descripción / Formulario Base                                                                                            |
| :---- | :-------------------------------------- | :-----------: | :------------------ | :----------------------------------------------------------------------------------------------------------------------- |
| T12   | Mantenimiento movimientos de inventario |       7       | 12/02/24 - 18/02/24 | Implementar la lógica y formularios para la gestión de guías y actas de inventario. **Base:** `frminv_movinventario.scx` |

**HU08: Gestión de Movimientos Contables**

- **Como** un usuario comercial,
- **Quiero** generar movimientos contables como asientos y archivos contables,
- **Para** poder contabilizar las ventas y compras realizadas.

| Tarea | Nombre de la Tarea             | Puntos (días) | Fechas              | Descripción / Formulario Base                                                                            |
| :---- | :----------------------------- | :-----------: | :------------------ | :------------------------------------------------------------------------------------------------------- |
| T13   | Mantenimiento asiento contable |       5       | 19/02/24 - 23/02/24 | Desarrollar la funcionalidad para la creación de asientos contables. **Base:** `frmcon_moviasientos.scx` |
| T14   | Mantenimiento files contables  |       2       | 24/02/24 - 25/02/24 | Implementar el mantenimiento de los archivos contables. **Base:** `frmcon_mantefileconta.scx`            |

## **Anexo C: Infraestructura Tecnológica del Entorno de Pruebas**

<a id="anexo-c-infraestructura-tecnologica-del-entorno-de-pruebas"></a>

Este anexo describe la infraestructura sobre la cual se realizaron las pruebas.

#### **Figura C.1: Topología de red y distribución de software de Enaco S.A. (Agencia Juliaca).** {#fig-c1-topologia-red}

![Topología de red y distribución de software de Enaco S.A.](media/fig-c1-topologia-red.png)<br>
_Fuente: Elaboración propia a partir de la documentación de [ENACO S.A.](#acronimo-enaco)_

#### **Tabla C.1: Especificaciones Técnicas del Servidor de Pruebas de Enaco S.A.** {#tabla-c1}

| **Componente**    | **Especificación**                                 |
| :---------------- | :------------------------------------------------- |
| **HARDWARE**      |                                                    |
| Fabricante        | Hewlett-Packard                                    |
| Modelo            | ProLiant DL320e Gen8                               |
| Procesador        | Intel(R) Xeon(R) CPU E3-1220 v3 @ 3.10GHz (4 CPUs) |
| Memoria RAM       | 20480MB                                            |
| **SOFTWARE**      |                                                    |
| Sistema Operativo | Windows Server 2008 R2 Standard 64-bit SP1         |
| Base de Datos     | Microsoft SQL Server 2012                          |
| Versión de Java   | JDK 11                                             |

_Fuente: Datos extraídos del servidor de producción de [ENACO S.A.](#acronimo-enaco) - Agencia Juliaca._

## **Anexo D: Análisis de Carga Transaccional**

<a id="anexo-d-analisis-de-carga-transaccional"></a>

Este anexo cuantifica la carga de trabajo transaccional diaria promedio, información vital para el diseño de las pruebas de carga.

#### **Tabla D.1: Comprobantes de Venta Diarios Generados por Unidad Operativa (Promedio 2012-2016).** {#tabla-d1}

| **Unidad Operativa** | **Venta Oficina/día** | **Venta Móvil/día** | **Total Venta/día** | **Participación (%)** |
| :------------------- | :-------------------: | :-----------------: | :-----------------: | :-------------------: |
| 21000 (Juliaca)      |         21.25         |        21.25        |      **42.50**      |      **24.28%**       |
| 22000 (Ayaviri)      |         5.85          |        32.38        |      **38.23**      |      **21.84%**       |
| 23000 (Azángaro)     |         1.15          |        19.38        |      **20.53**      |      **11.73%**       |
| 24000 (Juli)         |         0.90          |        17.38        |      **18.28**      |      **10.44%**       |
| 26000 (Arequipa)     |         17.70         |        20.00        |      **37.70**      |      **21.54%**       |
| 27000 (Puno)         |         11.30         |        6.50         |      **17.80**      |      **10.17%**       |
| **TOTAL**            |       **58.15**       |     **116.88**      |     **175.03**      |      **100.00%**      |

_Fuente: Base de datos de [ENACO S.A.](#acronimo-enaco), Agencia Juliaca._

## **Anexo E: Artefactos de Implementación de Software**

<a id="anexo-e-artefactos-de-implementacion-de-software"></a>

Este anexo detalla los artefactos de software clave desarrollados, tanto en el lado del cliente (Angular) como en el lado del servidor (Java/Spring).

#### **Tabla E.1: Detalles de Implementación de la Aplicación de Página Única (SPA).** {#tabla-e1}

| **`package.json`**                                                                                                                                                                                                         | **`angular.json`**                                                                                                                                                                                                                                                                                                                                                        |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"name": "app"`<br>`"version": "1.0.0"`<br>`"dependencies": {`<br>&nbsp;&nbsp;`"@angular/common": "^10.2.1",`<br>&nbsp;&nbsp;`"@angular/core": "^10.2.1",`<br>&nbsp;&nbsp;`"@angular/router": "^11.1.0"`<br> `...`<br> `}` | `"$schema": "./node_modules/@angular/cli/lib/config/schema.json",`<br>`"build": {`<br>&nbsp;&nbsp;`"builder": "@angular-devkit/build-angular:browser",`<br>&nbsp;&nbsp;`"options": {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`"outputPath": "dist/app",`<br>&nbsp;&nbsp;&nbsp;&nbsp;`"index": "src/index.html",`<br>&nbsp;&nbsp;&nbsp;&nbsp;`"main": "src/main.ts"`<br> `...`<br> `}` |

_Fuente: Extracto del código fuente._

#### **Tabla E.2: Resumen de Servicios Implementados en la Aplicación de Página Única.** {#tabla-e2}

| **Servicio** | **Método HTTP** | **N°** | **URI (Identificador de recursos uniforme)**             |
| :----------- | :-------------- | :----: | :------------------------------------------------------- |
| `compras`    | GET             |   1    | `${this.URL}/${unidadOperativa}/getSaldosIniciales`      |
|              | POST            |   6    | `${this.URL}/${unidadOperativa}/createComprobanCompra`   |
|              | PUT             |   8    | `${this.URL}/${unidadOperativa}/updateComprobanteCompra` |
| `ventas`     | GET             |   11   | `${this.URL}/${unidadOperativa}/getComprobanteVenta`     |
|              | POST            |   12   | `${this.URL}/${unidadOperativa}/createComprobanteVenta`  |
|              | PUT             |   13   | `${this.URL}/${unidadOperativa}/updateComprobanteVenta`  |

_Fuente: Extracto del código fuente (Tabla resumida)._

#### **Tabla E.3: Detalles de Implementación de la Aplicación Web Progresiva (PWA).** {#tabla-e3}

| **`angular.json`**                                                 | **`ngsw-config.json`**                                                                                                                                                                                     | **`manifest.webmanifest`**                                                                                                     |
| :----------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------- |
| `"serviceWorker": true,`<br>`"ngswConfigPath": "ngsw-config.json"` | `"name": "app",`<br>`"installMode": "prefetch",`<br>`"resources": {`<br>&nbsp;&nbsp;`"files": [`<br>&nbsp;&nbsp;&nbsp;&nbsp;`"/favicon.ico",`<br>&nbsp;&nbsp;&nbsp;&nbsp;`"/index.html"`<br> `...`<br> `]` | `"name": "app",`<br>`"short_name": "app",`<br>`"theme_color": "#f5f5f5",`<br>`"display": "standalone",`<br>`"start_url": "./"` |

_Fuente: Extracto del código fuente._

#### **Tabla E.4: Detalles de Implementación del Microservicio PWA.** {#tabla-e4}

| **`pom.xml` (Dependencias)**                                                                                                | **`PwaApplication.java` (Clase Principal)**                                              | **`application.yml` (Propiedades)**                                                                                     |
| :-------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| `<artifactId>spring-boot-starter-web</artifactId>`<br>`<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>` | `@SpringBootApplication`<br>`@EnableEurekaClient`<br>`public class PwaApplication {...}` | `spring:`<br>&nbsp;&nbsp;`application:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`name: PWA`<br>`server:`<br>&nbsp;&nbsp;`port: 4200` |

_Fuente: Extracto del código fuente._

#### **Tabla E.5: Detalles de Implementación del Microservicio de Registro (Registry).** {#tabla-e5}

| **`pom.xml` (Dependencias)**                                          | **`RegistryApplication.java` (Clase Principal)**                                              | **`application.yml` (Propiedades)**                                                                                                                                                  |
| :-------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `<artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>` | `@SpringBootApplication`<br>`@EnableEurekaServer`<br>`public class RegistryApplication {...}` | `server:`<br>&nbsp;&nbsp;`port: 8761`<br>`eureka:`<br>&nbsp;&nbsp;`client:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`registerWithEureka: false`<br>&nbsp;&nbsp;&nbsp;&nbsp;`fetchRegistry: false` |

_Fuente: Extracto del código fuente._

#### **Tabla E.6: Detalles de Implementación del Microservicio de Puerta de Enlace (Gateway).** {#tabla-e6}

| **`pom.xml` (Dependencias)**                                                                                                     | **`GatewayApplication.java` (Clase Principal)**                                              | **`application.yml` (Propiedades)**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| :------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `<artifactId>spring-cloud-starter-gateway</artifactId>`<br>`<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>` | `@SpringBootApplication`<br>`@EnableEurekaClient`<br>`public class GatewayApplication {...}` | `spring:`<br>&nbsp;&nbsp;`application:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`name: GATEWAY`<br>&nbsp;&nbsp;`cloud:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`gateway:`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`routes:`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- id: enaco`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`uri: lb://ENACO`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`predicates:`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- Path=/**` |

_Fuente: Extracto del código fuente._

#### **Tabla E.7: Detalles de Implementación del Microservicio Proxy.** {#tabla-e7}

| **`pom.xml` (Dependencias)**                                                                                                       | **`ProxyApplication.java` (Clase Principal)**                                                                       | **`Proxy.java` (Cliente Feign)**                                                                                                                                                                  |
| :--------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `<artifactId>spring-cloud-starter-openfeign</artifactId>`<br>`<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>` | `@SpringBootApplication`<br>`@EnableFeignClients`<br>`@EnableEurekaClient`<br>`public class ProxyApplication {...}` | `@FeignClient(name = "GATEWAY", url = "http://localhost:8080")`<br>`public interface Proxy {`<br>&nbsp;&nbsp;`@RequestMapping(...)`<br>&nbsp;&nbsp;`ResumenCompraOk getResumenCompra(...)`<br>`}` |

_Fuente: Extracto del código fuente._

#### **Tabla E.8: Detalles de Implementación del Microservicio ENACO.** {#tabla-e8}

| **`pom.xml` (Dependencias)**                                                                                                                                               | **`DataSourceConfig.java` (Configuración Clave)**                                                                                                                                                                                            | **`application.yml` (Propiedades)**                                                                                       |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| `<artifactId>spring-boot-starter-data-jdbc</artifactId>`<br>`<artifactId>mssql-jdbc</artifactId>`<br>`<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>` | `public class DataSourceConfig {`<br>&nbsp;&nbsp;`@Bean`<br>&nbsp;&nbsp;`public DataSource getDataSource(...) {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`MyRoutingDataSource ds = ...`<br>&nbsp;&nbsp;&nbsp;&nbsp;`return ds;`<br>&nbsp;&nbsp;`}`<br>`}` | `spring:`<br>&nbsp;&nbsp;`application:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`name: ENACO`<br>`server:`<br>&nbsp;&nbsp;`port: 8081` |

_Fuente: Extracto del código fuente._

#### **Tabla E.9: Recursos RESTful Expuestos por el Microservicio ENACO (Muestra).** {#tabla-e9}

| **Clase Controller**         | **N°** | **Método HTTP y URI**                                            |
| :--------------------------- | :----: | :--------------------------------------------------------------- |
| `AperturaController`         |   2    | `@GetMapping("/{cpID_UnidadOperativa}/getSaldosIniciales")`      |
|                              |   4    | `@PostMapping("/{cpID_UnidadOperativa}/createAperturaAnno")`     |
| `ComprobanteVentaController` |   29   | `@GetMapping("/{cpID_UnidadOperativa}/getComprobanteVenta")`     |
|                              |   30   | `@PostMapping("/{cpID_UnidadOperativa}/createComprobanteVenta")` |
| `InventarioController`       |   48   | `@GetMapping("/{cpID_UnidadOperativa}/getTipoDocumentos")`       |
|                              |   52   | `@PostMapping("/{cpID_UnidadOperativa}/createInventario")`       |

_Fuente: Extracto del código fuente (Tabla resumida)._

## **Anexo F: Evidencia de Despliegue y Vistas de la Aplicación**

<a id="anexo-f-evidencia-de-despliegue-y-vistas-de-la-aplicación"></a>

Este anexo contiene capturas de pantalla que ilustran el proceso de despliegue, la configuración de la infraestructura y el funcionamiento de la aplicación desarrollada.

#### **Figura F.1: Archivo ejecutable del microservicio PWA (`pwa-0.0.1-SNAPSHOT.jar`).** {#fig-f1-archivo-jar-pwa}

![Archivo ejecutable del microservicio PWA](media/fig-f1-archivo-jar-pwa.png)
_Fuente: Captura de pantalla del sistema de archivos del servidor._

#### **Figura F.2: Registro del microservicio PWA en el dashboard de Eureka.** {#fig-f2-registro-pwa-eureka}

![Registro del microservicio PWA en Eureka](media/fig-f2-registro-pwa-eureka.png)
_Fuente: Captura de pantalla del dashboard de Eureka._

#### **Figura F.3: Diálogo de instalación de la PWA en el navegador.** {#fig-f3-dialogo-instalacion-pwa}

![Diálogo de instalación de la PWA](media/fig-f3-dialogo-instalacion-pwa.png)
_Fuente: Captura de pantalla del navegador web._

#### **Figura F.4: Acceso directo a la PWA instalado en el escritorio del sistema operativo.** {#fig-f4-acceso-directo-pwa}

![Acceso directo a la PWA](media/fig-f4-acceso-directo-pwa.png)
_Fuente: Captura de pantalla del escritorio de Windows._

#### **Figura F.5: Archivos ejecutables `.jar` de los microservicios del lado del servidor.** {#fig-f5-archivos-jar-microservicios}

![Archivos ejecutables .jar](media/fig-f5-archivos-jar-microservicios.png)
_Fuente: Captura de pantalla del sistema de archivos del servidor._

#### **Figura F.6: Despliegue de microservicios del servidor en el dashboard de Eureka.** {#fig-f6-despliegue-eureka}

![Dashboard de Eureka con todos los servicios.](media/fig-f6-despliegue-eureka.png)
_Fuente: Captura de pantalla del dashboard de Eureka durante las pruebas._

#### **Figura F.7: Interfaz de Ingreso al Sistema (Login).** {#fig-f7-interfaz-login}

![Pantalla de Login.](media/fig-f7-interfaz-login.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

#### **Figura F.8: Interfaz para establecer Fecha y Área de Trabajo.** {#fig-f8-interfaz-fecha-area}

![Establecer Fecha y Área de Trabajo](media/fig-f8-interfaz-fecha-area.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

#### **Figura F.9: Panel de inicio de la aplicación web.** {#fig-f9-panel-inicio}

![Panel de Inicio.](media/fig-f9-panel-inicio.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

#### **Figura F.10: Interfaz para mantenimiento de año y generación de saldos iniciales.** {#fig-f10-interfaz-mantenimiento-anio}

![Mantenimiento de año y saldos](media/fig-f10-interfaz-mantenimiento-anio.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

#### **Figura F.11: Interfaz para establecer fecha y área de trabajo dentro de la aplicación.** {#fig-f11-interfaz-fecha-area-app}

![Establecer fecha y área de trabajo](media/fig-f11-interfaz-fecha-area-app.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

#### **Figura F.12: Interfaz para el mantenimiento de comprobantes de venta.** {#fig-f12-interfaz-comprobantes-venta}

![Formulario de Comprobante de Venta.](media/fig-f12-interfaz-comprobantes-venta.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

#### **Figura F.13: Interfaz para el mantenimiento de fechas de venta.** {#fig-f13-interfaz-fechas-venta}

![Mantenimiento de fechas de venta](media/fig-f13-interfaz-fechas-venta.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

#### **Figura F.14: Interfaz para el mantenimiento de comprobantes de compra.** {#fig-f14-interfaz-comprobantes-compra}

![Formulario de Comprobante de Compra.](media/fig-f14-interfaz-comprobantes-compra.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

#### **Figura F.15: Interfaz para el mantenimiento de fechas de compra.** {#fig-f15-interfaz-fechas-compra}

![Mantenimiento de fechas de compra](media/fig-f15-interfaz-fechas-compra.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

#### **Figura F.16: Interfaz para generar guías de remisión y actas de inventario.** {#fig-f16-interfaz-guias-actas}

![Formulario de Guías de Remisión.](media/fig-f16-interfaz-guias-actas.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

#### **Figura F.17: Interfaz para generar Files Contables.** {#fig-f17-interfaz-files-contables}

![Generar Files Contables](media/fig-f17-interfaz-files-contables.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

#### **Figura F.18: Interfaz para generar Asientos Contables.** {#fig-f18-interfaz-asientos-contables}

![Formulario de Asientos Contables.](media/fig-f18-interfaz-asientos-contables.png)
_Fuente: Captura de pantalla de la aplicación web desarrollada._

## **Anexo G: Resultados Detallados de Pruebas de Carga (Apache JMeter)**

<a id="anexo-g-resultados-detallados-de-pruebas-de-carga-apache-jmeter"></a>

Este anexo presenta los resultados numéricos completos generados por Apache JMeter durante las pruebas de carga y estrés.

### **G.1. Resultados: Arquitectura de Microservicios**

#### **Figura G.1: Resumen de solicitudes HTTP para la arquitectura de microservicios.** {#fig-g1-resumen-http-microservicios}

![Gráfico de Resumen JMeter - Microservicios.](media/fig-g1-resumen-http-microservicios.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Tabla G.1: Resultados Agregados de la Prueba de Carga (Microservicios).** {#tabla-g1}

| **Label**      | **# Samples** | **FAIL** | **Error %** | **Average (ms)** | **Min (ms)** | **Max (ms)** | **95th Pctl (ms)** | **Throughput/sec** |
| :------------- | :-----------: | :------: | :---------: | :--------------: | :----------: | :----------: | :----------------: | :----------------: |
| VENTA PUNO     |      461      |   139    |   30.15%    |      172.25      |      29      |     1858     |       358.40       |        7.77        |
| VENTA JULIACA  |      469      |   141    |   30.06%    |      164.13      |      30      |     881      |       351.50       |        7.80        |
| VENTA JULI     |      465      |   139    |   29.89%    |      163.66      |      30      |     841      |       326.70       |        7.78        |
| VENTA AZANGARO |      466      |   140    |   30.04%    |      158.44      |      20      |     1743     |       286.30       |        7.79        |
| VENTA AYAVIRI  |      467      |   142    |   30.41%    |      161.55      |      36      |     1336     |       306.00       |        7.80        |
| VENTA AREQUIPA |      462      |   132    |   28.57%    |      164.40      |      24      |     1629     |       312.85       |        7.77        |
| COMPRA SANDIA  |      463      |   134    |   28.94%    |      177.06      |      33      |     1661     |       357.20       |        7.76        |
| **Total**      |   **3253**    | **967**  | **29.73%**  |    **165.91**    |    **20**    |   **1858**   |     **322.60**     |     **54.12**      |

_Fuente: Reporte agregado de Apache JMeter para la arquitectura de microservicios._

#### **Figura G.2: Datos de respuesta para la petición HTTP de venta en Juliaca (Microservicios).** {#fig-g2-datos-respuesta-juliaca-micro}

![Datos de respuesta Venta Juliaca](media/fig-g2-datos-respuesta-juliaca-micro.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.3: Datos de respuesta para la petición HTTP de venta en Ayaviri (Microservicios).** {#fig-g3-datos-respuesta-ayaviri-micro}

![Datos de respuesta Venta Ayaviri](media/fig-g3-datos-respuesta-ayaviri-micro.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.4: Datos de respuesta para la petición HTTP de venta en Azángaro (Microservicios).** {#fig-g4-datos-respuesta-azangaro-micro}

![Datos de respuesta Venta Azángaro](media/fig-g4-datos-respuesta-azangaro-micro.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.5: Datos de respuesta para la petición HTTP de venta en Juli (Microservicios).** {#fig-g5-datos-respuesta-juli-micro}

![Datos de respuesta Venta Juli](media/fig-g5-datos-respuesta-juli-micro.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.6: Datos de respuesta para la petición HTTP de compra en Sandia (Microservicios).** {#fig-g6-datos-respuesta-sandia-micro}

![Datos de respuesta Compra Sandia](media/fig-g6-datos-respuesta-sandia-micro.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.7: Datos de respuesta para la petición HTTP de venta en Arequipa (Microservicios).** {#fig-g7-datos-respuesta-arequipa-micro}

![Datos de respuesta Venta Arequipa](media/fig-g7-datos-respuesta-arequipa-micro.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.8: Datos de respuesta para la petición HTTP de venta en Puno (Microservicios).** {#fig-g8-datos-respuesta-puno-micro}

![Datos de respuesta Venta Puno](media/fig-g8-datos-respuesta-puno-micro.png)
_Fuente: Reporte generado por Apache JMeter._

### **G.2. Resultados: Arquitectura Monolítica**

#### **Figura G.9: Resumen de solicitudes HTTP para la arquitectura monolítica.** {#fig-g9-resumen-http-monolitica}

![Gráfico de Resumen JMeter - Monolítica.](media/fig-g9-resumen-http-monolitica.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Tabla G.2: Resultados de la Prueba de Carga para la Arquitectura Monolítica.** {#tabla-g2}

| **Label**           | **# Samples** | **FAIL** | **Error %** | **Average (ms)** | **Min (ms)** | **Max (ms)** | **95th Pctl (ms)** | **Throughput/sec** |
| :------------------ | :-----------: | :------: | :---------: | :--------------: | :----------: | :----------: | :----------------: | :----------------: |
| Agencia juliaca     |       1       |    0     |    0.00%    |     3235.00      |     3235     |     3235     |      3235.00       |        0.31        |
| Usuario comercial 1 |       1       |    0     |    0.00%    |      317.00      |     317      |     317      |       317.00       |        3.15        |
| Usuario comercial 2 |       1       |    0     |    0.00%    |      292.00      |     292      |     292      |       292.00       |        3.42        |
| Usuario comercial 3 |       1       |    0     |    0.00%    |      322.00      |     322      |     322      |       322.00       |        3.11        |
| Usuario comercial 4 |       1       |    0     |    0.00%    |      356.00      |     356      |     356      |       356.00       |        2.81        |
| Usuario comercial 5 |       1       |    0     |    0.00%    |      600.00      |     600      |     600      |       600.00       |        1.67        |
| Usuario comercial 6 |       1       |    0     |    0.00%    |      317.00      |     317      |     317      |       317.00       |        3.15        |
| Usuario comercial 7 |       1       |    0     |    0.00%    |      302.00      |     302      |     302      |       302.00       |        3.31        |
| Usuario comercial 8 |       1       |    0     |    0.00%    |      306.00      |     306      |     306      |       306.00       |        3.27        |
| Usuario comercial 9 |       1       |    0     |    0.00%    |      422.00      |     422      |     422      |       422.00       |        2.37        |

_Fuente: Reporte de línea base (sin concurrencia) de Apache JMeter para la arquitectura monolítica._

#### **Figura G.10: Datos de respuesta para la petición HTTP de venta en Juliaca (Monolítica).** {#fig-g10-datos-respuesta-juliaca-mono}

![Datos de respuesta Venta Juliaca Monolítica](media/fig-g10-datos-respuesta-juliaca-mono.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.11: Datos de respuesta para la petición HTTP de venta en Ayaviri (Monolítico).** {#fig-g11-datos-respuesta-ayaviri-mono}

![Datos de respuesta Venta Ayaviri](media/fig-g11-datos-respuesta-ayaviri-mono.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.12: Datos de respuesta para la petición HTTP de venta en Azángaro (Monolítico).** {#fig-g12-datos-respuesta-azangaro-mono}

![Datos de respuesta Venta Azángaro](media/fig-g12-datos-respuesta-azangaro-mono.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.13: Datos de respuesta para la petición HTTP de venta en Juli (Monolítico).** {#fig-g13-datos-respuesta-juli-mono}

![Datos de respuesta Venta Juli](media/fig-g13-datos-respuesta-juli-mono.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.14: Datos de respuesta para la petición HTTP de compra en Sandia (Monolítico).** {#fig-g14-datos-respuesta-sandia-mono}

![Datos de respuesta Compra Sandia](media/fig-g14-datos-respuesta-sandia-mono.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.15: Datos de respuesta para la petición HTTP de venta en Arequipa (Monolítico).** {#fig-g15-datos-respuesta-arequipa-mono}

![Datos de respuesta Venta Arequipa](media/fig-g15-datos-respuesta-arequipa-mono.png)
_Fuente: Reporte generado por Apache JMeter._

#### **Figura G.16: Datos de respuesta para la petición HTTP de venta en Puno (Monolítico).** {#fig-g16-datos-respuesta-puno-mono}

![Datos de respuesta Venta Puno](media/fig-g16-datos-respuesta-puno-mono.png)
_Fuente: Reporte generado por Apache JMeter._

## **Anexo H: Matriz de Consistencia**

<a id="anexo-h-matriz-de-consistencia"></a>

Este anexo presenta la matriz de consistencia, que resume y alinea los componentes clave de la investigación para asegurar su coherencia lógica.

## **Tabla H.1: Matriz de Consistencia de la Investigación.** {#tabla-h1}

| **Problema de Investigación**                                                                                                                                                             | **Objetivos de Investigación**                                                                                                                           | **Hipótesis**                                                                                                                                   | **Variables e Indicadores**                                                                                                                                                              | **Metodología**                                                                                                                                                                                                                                                                                       |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **General:**<br>¿Puede un modelo de microservicios mejorar significativamente el rendimiento, disponibilidad y tiempo de respuesta en [ENACO S.A.](#acronimo-enaco) frente a un monolito? | **General:**<br>Determinar si el modelo de microservicios mejora significativamente los indicadores clave en comparación con la arquitectura monolítica. | **General:**<br>El modelo de microservicios funciona significativamente mejor en los indicadores clave en comparación con el modelo monolítico. | **Variable Independiente:**<br>- Tipo de Arquitectura de Software<br>**Indicadores:**<br>1. Arquitectura Monolítica<br>2. Arquitectura de Microservicios                                 | **Tipo:** Experimental, Explicativa.<br>**Diseño:** Cuasi-experimental.<br>**Población:** Usuarios del sistema [SIE](#acronimo-sie).<br>**Muestra:** 9 usuarios concurrentes simulados.<br>**Instrumento:** Apache JMeter.<br>**Análisis:** Estadística descriptiva e inferencial (Prueba t-Student). |
| **Específicos:**<br>1. ¿Mejora el **tiempo de respuesta**?<br>2. ¿Mejora la **disponibilidad**?<br>3. ¿Mejora el **rendimiento**?                                                         | **Específicos:**<br>1. Evaluar el tiempo de respuesta.<br>2. Evaluar la disponibilidad.<br>3. Evaluar el rendimiento.                                    | **Específicas:**<br>1. El tiempo de respuesta es menor.<br>2. La disponibilidad es mayor.<br>3. El rendimiento es mayor.                        | **Variables Dependientes:**<br>1. **Tiempo de Respuesta:** Milisegundos (ms).<br>2. **Disponibilidad:** Porcentaje (%) de éxito.<br>3. **Rendimiento:** Peticiones por minuto (pet/min). |                                                                                                                                                                                                                                                                                                       |
