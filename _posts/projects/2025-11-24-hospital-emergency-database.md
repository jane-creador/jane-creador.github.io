---
title: "Hospital emergency service — database design in MySQL"
description: "E-R model, logical model and MySQL implementation for an emergency department, based on an interview with a physician."
date: 2025-11-24 12:00:00 -0600
categories: [Projects]
tags: [mysql, sql, data-modeling, databases, healthcare]
image:
  path: /assets/img/projects/hospital-db-cover.webp
  alt: "urgencias_db entity diagram"
featured: true
title_es: "Servicio de urgencias — diseño de base de datos en MySQL"
role: "Individual project"
role_es: "Proyecto individual"
summary: "Designing data for a service where decisions are made in seconds: E-R model, logical model and MySQL implementation."
summary_es: "Diseño de datos para un servicio donde las decisiones se toman en segundos: modelo E-R, modelo lógico e implementación en MySQL."
stack: "MySQL · SQL · phpMyAdmin · MongoDB"
translated: true
translation: /es/posts/hospital-emergency-database/
---


*Integrative product, Database Design and Management — B.S. in Web Systems Development, Universidad de Guadalajara.*

## Introduction

This work addresses data design applied to an emergency service. In it I explain my findings and why they matter: because of the critical nature of this service, the correct organization of data directly affects the quality of care and immediate decision-making.

## Justification

I obtained the information for this exercise thanks to Dr. Ana del Angel, internal medicine physician and rheumatology resident at the *Hospital Civil de Guadalajara "Fray Antonio Alcalde"*, a public high-specialty hospital (3rd-level emergency area).

I gathered general data about schedules, staff organization, care flows and basic records. This allowed me to understand the operational structure of the service and the roles involved. The service operates with multiple profiles: cleaning staff and stretcher-bearers, emergency physicians, nursing, residents and students. On average it requires at least ten doctors and nurses per shift, plus a head nurse. The area is divided into four main zones — Shock, Green, Yellow and Procedures — and there are three shifts a day, each with at least one emergency physician in charge.

### Why it matters

Operational and medical staff deal every day with huge numbers of new and returning patients, medication codes, specialists to share information with… Safe access to that information is decisive. A clear example is a patient's clinical record and its retrieval over the years: data from decades ago can affect the present day, and it is still valuable for **future predictions** about diseases or trends.

In emergencies, where decisions must be made in seconds, having all the corresponding, complete data at hand is literally vital. When I asked what the consequences of losing access to clinical records would be, the answer was:

> "… Losing our patients' information… Years and years of studies. The loss isn't even calculable."

Although IMSS hospitals store everything in the cloud and are connected through the same network, this hospital doesn't store its information in the cloud — a high vulnerability that should be addressed.

I decided on an extreme synthesis, taking only the essential elements for the conceptual design: the main entities (employee, health staff, ambulance driver, hospital, ambulance and patient) and the basic relationships that model how the service works.

## Logical model (excerpt)

**Employee**

| Field | Data type | Key | Description |
| --- | --- | --- | --- |
| ID_codigo | INT AUTO_INCREMENT | PK | Unique employee identifier |
| nombre_completo | VARCHAR(100) | | Full name |
| fecha_nacimiento | DATE | | Date of birth |
| email | VARCHAR(100) | UNIQUE | Email |
| telefono | VARCHAR(20) | | Phone number |

**Patient**

| Field | Data type | Key |
| --- | --- | --- |
| ID_paciente | INT AUTO_INCREMENT | PK |
| numero | VARCHAR(20) | |
| nombre_completo | VARCHAR(200) | |
| fecha_nacimiento | DATE | |
| telefono | VARCHAR(20) | |
| alergias | VARCHAR(200) | |
| motivo_urgencia | VARCHAR(250) | |

Other tables: **Ambulance driver** and **Health staff** (both specializations of Employee, PK = FK), **Hospital** and **Trip** (FK to driver and hospital).

## Implementation in MySQL

I implemented the `urgencias_db` database in MySQL and created the tables, each with its primary and foreign keys, configuring the relationships so the information stayed correctly connected. I checked in phpMyAdmin that the constraints worked.

```sql
CREATE TABLE Empleado (
  ID_codigo INT AUTO_INCREMENT PRIMARY KEY,
  nombre_completo VARCHAR(100) NOT NULL,
  fecha_nacimiento DATE NOT NULL,
  email VARCHAR(100) UNIQUE,
  telefono VARCHAR(20)
);
```

## Security

Since much hospital information is handled in local systems and not in the cloud, the design prioritizes simple, controlled structures with less exposure to external risks:

- **Referential integrity:** `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE` and `NOT NULL` to guarantee structural consistency and prevent duplicates or orphan records.
- **Backup and recovery:** automatic incremental and full backups, with periodic restore checks.
- **Validation:** all input checked for type, length and format to prevent corrupt or inconsistent records.

## Optimization

To check query optimization through the primary key, I ran `EXPLAIN` on a query filtered by `ID_paciente`. The execution plan showed MySQL used the `PRIMARY` index (`type = const`), confirming the search goes directly to the record without scanning the whole table.

## Personal conclusions

At the start I assumed the most important part would be the data design and model. When I finished it, and completed the justification and reflected on its importance, I realized why that last part was actually the best: I finally understood *what is this thing about data?* and its crucial position for any organization to work optimally.

I found the topic very exciting, but I also questioned its difficulty. I decided to focus on the first and most basic steps: cover little, but do it well. This exercise also helped me value another essential skill for a data analyst: the ability to synthesize. I had to discern and leave aside a lot of information to focus only on the essential, and that undoubtedly brings a lot of efficiency.

Even though it is still a beginner-level academic task, choosing the **emergency service** in **medical care** was the best choice to understand, in an integral way, how crucial — even critical — the correct use and management of databases, SQL and information are.

## Bibliography

1. Disco Duro de Roer. (2025). *Curso modelo entidad relación para diseñar bases de datos*. <https://discoduroderoer.es/curso-modelo-entidad-relacion-para-disenar-bases-de-datos/>
2. DiscoDurodeRoer. (2024). *Curso modelo entidad relación (MER): Aprende a diseñar tus bases de datos* [Video]. YouTube.
3. DiscoDurodeRoer. (2025). *5 ejercicios de modelo entidad relación* [Video]. YouTube. <https://www.youtube.com/watch?v=_OXqqOFKNb4>
