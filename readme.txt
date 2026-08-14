# Prácticas de Bases de Datos: SQL y PL/SQL

Este repositorio contiene la resolución de diversas prácticas y ejercicios de la asignatura de **Bases de Datos**. El objetivo principal de estos ejercicios es aplicar conceptos avanzados de consulta y manipulación de datos utilizando **SQL** y programación estructurada en bases de datos con **PL/SQL** (Oracle).

## Tecnologías y Herramientas

*   **Lenguajes:** SQL, PL/SQL.
*   **Sistema Gestor de Bases de Datos (SGBD):** Oracle Database (o sistema compatible utilizado en clase).
*   **Entorno de desarrollo:** SQL*Plus, Oracle SQL Developer o herramienta similar.

---

##  Estructura del Repositorio y Conceptos Aplicados

El repositorio está dividido en diferentes bloques de ejercicios (Prácticas 2, 3 y 5) que abarcan desde consultas de selección hasta la programación de scripts lógicos.

### Práctica 2 y 3: Consultas SQL Avanzadas

En esta sección se resuelven problemas complejos de extracción y análisis de datos utilizando SQL.

**Conceptos clave aplicados:**
*   **Funciones de cadena:** Uso intensivo de `SUBSTR()`, `LENGTH()`, `LIKE` y otras funciones para manipular y filtrar por patrones específicos (ej. números de teléfono, DNI, nombres).
*   **Filtrado y Agrupación:** Uso de `DISTINCT`, `GROUP BY`, `HAVING` y funciones de agregación (`COUNT`, `AVG`, `MAX`) para analizar métricas (ej. participación de votantes, certidumbre de consultas).
*   **Ordenación:** Uso de `ORDER BY` y la sentencia `CASE WHEN` para implementar lógicas de ordenación personalizadas (ej. ordenación específica de localidades).
*   **Subconsultas y Joins:** Consultas anidadas para relacionar tablas (Votantes, Localidades, Comunidades, Consultas) y comparar métricas (ej. localidades con habitantes por encima de un umbral dinámico, medias superiores a la media global).
*   **Alias y formateo:** Personalización de los resultados y creación de columnas calculadas (ej. "Mayoría de edad" basada en fechas de nacimiento).

### Práctica 5: Programación en PL/SQL

En este bloque se utilizan las capacidades procedimentales de PL/SQL para automatizar procesos y manipular datos de forma dinámica.

**Conceptos clave aplicados:**
*   **Bloques Anónimos:** Uso de la estructura `DECLARE`, `BEGIN`, `END` para ejecutar lógica de negocio.
*   **Cursores y Registros:** Declaración y recorrido de cursores (`%ROWTYPE`) para iterar sobre conjuntos de datos complejos sin cargar la memoria, como en el cálculo del total de resultados por partido.
*   **Estructuras de Control:** Uso de condicionales y bucles (`IF/THEN`, `WHILE`, `FOR`) para categorizar datos, como clasificar a los votantes por "década de nacimiento" y "nivel de participación".
*   **Manipulación de Fechas:** Cálculo de intervalos de tiempo exactos (años, meses y días) entre fechas de eventos (ej. cronograma de creación de partidos políticos).
*   **Sentencias DML y DDL Dinámicas:** 
    *   `INSERT` y `UPDATE` con cálculos matemáticos en tiempo de ejecución (ej. redistribución equitativa de presupuestos tras añadir un nuevo partido).
    *   `ALTER TABLE` para añadir columnas y actualizar registros de forma masiva (ej. marcar votantes con baja participación).
    *   Generación dinámica de tablas (`CREATE TABLE`), inserción de datos agregados (tasas poblacionales) y recálculo automático de porcentajes al insertar nuevas filas.

---
