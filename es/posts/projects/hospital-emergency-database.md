---
layout: post
lang: es-ES
title: "Servicio de urgencias — diseño de base de datos en MySQL"
description: "Modelo E-R, modelo lógico e implementación en MySQL para un servicio de urgencias, a partir de una entrevista con una médica."
date: 2025-11-24 12:00:00 -0600
permalink: /es/posts/hospital-emergency-database/
translation: /posts/hospital-emergency-database/
categories: [Projects]
tags: [mysql, sql, data-modeling, databases, healthcare]
image:
  path: /assets/img/projects/hospital-db-cover.webp
  alt: "urgencias_db entity diagram"
comments: true
toc: true
---


*Producto integrador, Diseño y Gestión de Base de Datos — Licenciatura en Desarrollo de Sistemas Web, Universidad de Guadalajara.*

## Introducción

El presente trabajo aborda el diseño de datos aplicado a un servicio de urgencias, en el desarrollo del mismo explico mis hallazgos y la razón de su importancia debido a la naturaleza crítica de este servicio, la correcta organización de los datos impacta directamente en la calidad de la atención y en la toma de decisiones inmediatas.

## Justificación

Para el ejercicio, obtuve la información gracias a la M.I. Ana del Angel, médica internista y residente de Reumatología del *Hospital Civil de Guadalajara "Fray Antonio Alcalde"*, hospital público de alta especialidad, área de Urgencias 3er nivel.

Obtuve datos generales sobre horarios, organización del personal, flujos de atención y registros básicos. Esto me permitió entender la estructura operativa del servicio y los roles que intervienen. Con esa retroalimentación identifiqué la información mínima indispensable para gestionar el área. A partir de ello elaboré un diseño de base de datos simplificado.

La médica me explicó que el servicio opera con múltiples perfiles: personal de limpieza y camilleros, médicos urgenciólogos, enfermería, residentes y estudiantes. Urgencias es un servicio de nivel 3 y, en promedio, requieren al menos diez médicos y enfermeros por turno, además de un jefe de enfermería. También me comentó que el área se divide en cuatro zonas principales: Choque, Verde, Amarilla y Procedimientos, cada una con necesidades específicas de personal. Mencionó además que existe una organización estricta de turnos (tres turnos diarios) y que por cada turno debe haber al menos un médico urgenciólogo responsable.

### Importancia

Tanto el personal operativo como el personal médico se cruzan diariamente con cantidades enormes de pacientes nuevos y viejos, claves de medicamentos, especialistas con quienes rebotar información… etc, el alcance seguro de dicha información es decisivo.

Un ejemplo muy claro es el análisis y expediente clínico de un paciente, y la recuperación del mismo a través de años. Puede haber datos de hace décadas afectando en el mismo día presente, e incluso sigue siendo valioso para hacer **predicciones futuras** sobre enfermedades o tendencias de padecimientos, claves de medicamentos, registros de signos vitales, historial de alergias.

En el caso específico de urgencias, donde obligadamente se toman las decisiones en segundos, tener al alcance todos los datos correspondientes e íntegros, es literalmente vital. Cuando le pregunté cuáles serían las consecuencias de no tener el acceso a los sistemas o registros clínicos ella respondió:

> "… Perder la información de nuestros pacientes… Años y años de estudios. La pérdida no es siquiera calculable."

A pesar de confirmar que en hospitales del IMSS se guarda todo en la nube e incluso tienen acceso a las bases de datos del resto de hospitales porque están conectados por la misma red, en este hospital no guardan la información en la nube y es justo una alta vulnerabilidad que debería atenderse.

He decidido hacer una extrema sintetización, y tomo únicamente los elementos esenciales en el diseño conceptual, enfocándome en las entidades principales (empleado, personal sanitario, conductor de ambulancia, hospital, ambulancia y paciente) y en las relaciones básicas que permiten modelar de manera clara el funcionamiento general del servicio.

## Modelo lógico (extracto)

**Empleado**

| Campo | Tipo de dato | Clave | Descripción |
| --- | --- | --- | --- |
| ID_codigo | INT AUTO_INCREMENT | PK | Identificador único del empleado |
| nombre_completo | VARCHAR(100) | | Nombre completo del empleado |
| fecha_nacimiento | DATE | | Fecha de nacimiento |
| email | VARCHAR(100) | ÚNICO | Correo electrónico del empleado |
| telefono | VARCHAR(20) | | Número de teléfono |

**Paciente**

| Campo | Tipo de dato | Clave |
| --- | --- | --- |
| ID_paciente | INT AUTO_INCREMENT | PK |
| numero | VARCHAR(20) | |
| nombre_completo | VARCHAR(200) | |
| fecha_nacimiento | DATE | |
| telefono | VARCHAR(20) | |
| alergias | VARCHAR(200) | |
| motivo_urgencia | VARCHAR(250) | |

Otras tablas: **Conductor de ambulancia** y **Personal sanitario** (ambas especializaciones de Empleado, PK = FK), **Hospital** y **Viaje** (FK a conductor y hospital).

## Implementación en MySQL

En esta etapa implementé mi base de datos `urgencias_db` en MySQL y creé las tablas que necesitaba, cada una con su llave primaria y sus llaves foráneas. Fui configurando las relaciones entre las tablas para asegurar que la información quedara conectada correctamente. También revisé en phpMyAdmin que las restricciones funcionaran bien.

```sql
CREATE TABLE Empleado (
  ID_codigo INT AUTO_INCREMENT PRIMARY KEY,
  nombre_completo VARCHAR(100) NOT NULL,
  fecha_nacimiento DATE NOT NULL,
  email VARCHAR(100) UNIQUE,
  telefono VARCHAR(20)
);
```

## Seguridad

En este contexto también consideré que gran parte de la información hospitalaria se maneja en sistemas locales y no en la nube, por lo que el diseño prioriza estructuras sencillas, controladas y con menor exposición a riesgos externos.

- **Integridad referencial:** aplicar `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE` y `NOT NULL` para garantizar consistencia estructural y prevenir duplicados o registros huérfanos.
- **Respaldo y recuperación:** configurar backups automáticos incrementales y completos, con verificación periódica de restauración para asegurar disponibilidad ante fallas.
- **Validación y saneamiento:** asegurar que todos los datos ingresados pasen por validación de tipo, longitud y formato para prevenir registros corruptos o inconsistentes.

## Optimizaciones

Para comprobar la optimización de consultas mediante el uso de la clave primaria, se ejecutó el comando `EXPLAIN` sobre una consulta filtrada por `ID_paciente`. El plan de ejecución mostró que MySQL utilizó el índice `PRIMARY` (`type = const`), lo que confirma que la búsqueda se ejecuta de manera eficiente al acceder directamente al registro correspondiente sin escanear la tabla completa.

## Conclusiones personales

Al inicio de la actividad asumí que la parte más importante o sobresaliente sería el diseño y modelo de datos, al terminarlo y concluir con toda la parte de justificación y reflexionar sobre la importancia del mismo, me di cuenta por qué ésta última parte mencionada de la actividad fue de hecho la mejor; por fin entendí, ¿qué es esto de los datos? y su crucial posición para que cualquier organización funcione óptimamente.

La principal motivación fue gracias a que encontré el tema muy emocionante, pero también me cuestioné su dificultad. Lo que decidí fue concentrarme en los primeros y más básicos pasos, abarcar poco pero hacerlo bien. Este ejercicio también me sirvió para valorar otro elemento indispensable para un analista de datos, la capacidad de sintetizar. Tuve que discernir y dejar de lado mucha información para concentrarme únicamente en lo esencial, eso sin duda dota de mucha eficiencia.

A pesar de ser una tarea académica en un nivel todavía principiante, lo agradezco mucho, porque haber elegido el **servicio de urgencias** en el área de **atención médica**, fue sin duda la mejor elección como ejercicio para comprender integralmente lo crucial y hasta crítico del uso y manejo correcto de las BD, SQL y la información ya puestos objetivamente en práctica.

## Bibliografía

1. De Roer, D. D. (2025, 9 noviembre). *Curso modelo entidad relación para diseñar bases de datos*. Disco Duro de Roer. <https://discoduroderoer.es/curso-modelo-entidad-relacion-para-disenar-bases-de-datos/>
2. DiscoDurodeRoer. (2024, 21 diciembre). *Curso modelo entidad relación (MER): Aprende a diseñar tus bases de datos* [Vídeo]. YouTube.
3. DiscoDurodeRoer. (2025, 8 enero). *5 ejercicios de modelo entidad relación* [Vídeo]. YouTube. <https://www.youtube.com/watch?v=_OXqqOFKNb4>
