---
layout: post
lang: es-ES
title: "Lexi-Koh — light up your learning"
description: "Aplicación web para aprender vocabulario en inglés con tus propias listas, quizzes y una biblioteca digital."
date: 2026-11-26 12:00:00 -0600
permalink: /es/posts/lexi-koh/
translation: /posts/lexi-koh/
categories: [Projects]
tags: [flask, postgresql, railway, ux, education, ai-assisted]
image:
  path: /assets/img/projects/lexi-koh-home.webp
  alt: "Pantalla de inicio de Lexi-Koh"
live: https://web-production-c2828.up.railway.app
repo: https://github.com/jane-creador/lexi-koh-list
video: https://www.youtube.com/watch?v=g_StCkz063M
comments: true
toc: true
---



## Mi rol

**Product Owner y dirección.** Lexi-Koh es mi proyecto: definí la idea, la visión del producto, la experiencia de usuario, la identidad visual y el stack tecnológico, y construí y desplegué la aplicación (desarrollo asistido por IA, integración con PostgreSQL y despliegue en Railway).

El equipo fue parte esencial de la documentación del curso; gracias a ellas se completó todo el documento del proyecto:

| Integrante | Rol en Scrum |
| --- | --- |
| Esparza A. | Product Owner (PO) |
| Ana Lilia | Scrum Master (SM) |
| Ana Daniela | Developer (Dev) |

## Introducción

Lexi-Koh es una aplicación web para aprender vocabulario en inglés de manera personalizada. El usuario organiza palabras en listas por campos semánticos, o por un contexto específico que desee recordar, practica con quizzes de opción múltiple (A/B/C/D) y guarda recursos en una biblioteca digital.


## Nombre del proyecto

**Lexi-Koh, *light up your learning*.** El nombre surge a partir de unir dos conceptos: **léxico**; conjunto de palabras y cómo se organizan entre sí, de una lengua determinada, también vocabulario, representa las estructuras y la comunicación y **koh;** (del japonés *kō*, 光), que representa la luz y evoca claridad, guía y conocimiento. Dicha fusión apoya la misión del proyecto que es el aprendizaje personalizado de palabras.

Por su parte, el slogan **"light up your learning"** apoya el concepto, ya que es prácticamente una traducción directa, es simple, estilo que sigue marcas que imponen innovación.

## Planteamiento del problema

Uno de los desafíos más persistentes para los estudiantes de una segunda lengua es la retención efectiva del vocabulario. Gran parte de las palabras se adquiere en contexto, pero rara vez se retiene en el primer encuentro. Webb (2007) encontró que incluso diez encuentros con una palabra mejoran su reconocimiento, pero no bastan para poder usarla. Como resultado, el estudiante suele buscar y anotar la misma palabra varias veces sin llegar a fijarla.

Los métodos habituales para compensarlo tienen limitaciones claras. El cuaderno exige buscar definiciones manualmente, produce listas sueltas y difíciles de reorganizar, y se pierde con facilidad. Una hoja de cálculo puede mejorar la organización, pero no ofrece práctica interactiva. Por otra parte, las listas de palabras predeterminadas no se ajustan a las necesidades específicas de cada estudiante, lo que deriva en un aprendizaje mecánico y de corta duración.

## Contexto

Este problema es común entre estudiantes de una lengua extranjera que reúnen vocabulario a partir de clases, lecturas, conversaciones, películas, canciones o viajes, así como entre quienes se preparan para exámenes escolares o certificaciones como el TOEFL, IELTS o Cambridge. En la mayoría de los casos, ese vocabulario queda disperso entre libretas, archivos y recursos en línea, sin un sistema que lo integre ni que conserve el contexto en que fue aprendido.

Ante este escenario se propone Lexi-Koh, una aplicación web dinámica de arquitectura monolítica para el aprendizaje de vocabulario en inglés. La plataforma permite crear listas de vocabulario personalizadas y organizadas por contexto o tema (verbos, sustantivos, temarios de exámenes, jerga profesional o experiencias específicas). Esas listas se refuerzan mediante quizzes interactivos basados en la recuperación activa, y se complementan con una biblioteca digital para archivar notas, enlaces, videos, podcasts y otros recursos.

## Justificación

La propuesta retoma la experiencia de la Product Owner como pedagoga en el diseño de un modelo de aprendizaje **basado en la experiencia** y en el vínculo emocional del alumno con lo vivido y con su red de apoyo (compañeros, docentes, amigos y familia). Con base en ello, Lexi-Koh se sustenta en cinco fundamentos:

1. **Aprendizaje experiencial y contexto.** El conocimiento se construye a partir de la experiencia (Kolb, 1984), y la información se recuerda mejor cuando está ligada al contexto en que se aprendió (Godden & Baddeley, 1975). Por ello, el usuario no solo registra palabras, sino también el contexto del que provienen, con notas, enlaces, vídeos, cita a películas o libros y pronunciación.
2. **Emoción y memoria.** Las emociones intervienen directamente en la atención, la memoria y el aprendizaje (Immordino-Yang & Damasio, 2007). Una palabra asociada a una experiencia significativa tiene más probabilidades de recordarse.
3. **Aprendizaje significativo.** El conocimiento nuevo se retiene cuando se relaciona con lo que el estudiante ya conoce (Ausubel, 2000). Las listas creadas a partir de la propia experiencia ofrecen ese anclaje; las listas predeterminadas, no.
4. **Recuperación activa.** Practicar recordando, y no solo releyendo, mejora la retención a largo plazo (Roediger & Karpicke, 2006). Esto es lo que aplican los quizzes de la plataforma.
5. **Aprendizaje a través del juego.** La incorporación de elementos de juego en contextos educativos, conocida como gamificación, tiene efectos positivos en el aprendizaje, la motivación y la conducta del estudiante (Sailer & Homner, 2020). En Lexi-Koh, el quiz convierte el repaso en un reto: el usuario se pone a prueba con su propio vocabulario y recibe retroalimentación inmediata sobre sus respuestas.

De este modo, Lexi-Koh además de ayudar a memorizar palabras, también integra en un solo espacio el vocabulario, su contexto y su práctica. Así ofrece una estructura que favorece la memorización duradera y el aprendizaje significativo. Crear sus propias listas a partir de la experiencia personal del estudiante y poder registrar notas de qué le hizo recordar cada palabra, fortalece el vínculo entre vocabulario, experiencia y emoción.

![Pantalla del quiz de Lexi-Koh](/assets/img/projects/lexi-koh-quiz.webp)
_Interfaz del quiz: una pregunta, cuatro opciones_

## Framework seleccionado y justificación

| Componente | Decisión | Problema que resuelve |
| --- | --- | --- |
| Lenguaje | Python | Permite integrar IA a futuro sin cambiar de stack |
| Framework | Flask | Backend, base de datos y templates HTML en un solo proyecto, sin separar frontend y backend |
| Base de datos | PostgreSQL (SQL relacional) | Datos con estructura fija y relaciones claras (listas, palabras, progreso de quizzes y colecciones de recursos) |
| Servidor de aplicaciones | Gunicorn, con 2 workers | Atiende varias peticiones al mismo tiempo, no una por una |
| Hospedaje e infraestructura | Railway: monolito con escalado vertical automático y réplicas horizontales | Deploy rápido y prácticamente automatizado; soporta el crecimiento de usuarios repartiendo el tráfico entre varias instancias |
| Microservicios y contenedores | No aplica | Crece en capacidad sin la complejidad de conectar varios sistemas |

![Arquitectura tecnológica de Lexi-Koh](/assets/img/projects/lexi-koh-architecture.webp)
_Monolito Flask con PostgreSQL, desplegado en Railway_

**Flask.** En Lexi-Koh, la prioridad era contar con una aplicación funcional y desplegada en poco tiempo. No se buscaba separar frontend y backend en servidores distintos ni configurar APIs para comunicarlos. Flask permitió conectar el backend, PostgreSQL y las plantillas HTML en un solo proyecto, que se despliega en Railway de forma casi automatizada.

**Python y la integración de inteligencia artificial.** Python se eligió pensando en la evolución del proyecto. Actualmente, Lexi-Koh es una aplicación de vocabulario con quizzes, pero Python permite incorporar nuevas funciones sin cambiar de stack:

- **Generación automática de listas:** un botón que cree una lista de vocabulario por tema y nivel (por ejemplo, «Kitchen, nivel A2») mediante la API de OpenAI o Gemini.
- **Asistente de estudio:** una herramienta que analice las listas del usuario y sugiera vocabulario faltante.
- **Repaso personalizado:** detección de las palabras que el usuario olvida con más frecuencia para mostrarlas de nuevo en el momento adecuado, con aprendizaje automático aplicado al historial de quizzes.

**PostgreSQL.** Lexi-Koh maneja datos con estructura fija y relaciones claras: una lista tiene muchas palabras, cada palabra pertenece a una lista y cada usuario tiene un historial de quizzes. En Railway, PostgreSQL se agrega como un servicio más y las variables de conexión (como `DATABASE_URL`) se generan automáticamente.

## Componentes funcionales

| Componente | Qué hace |
| --- | --- |
| Administración de vocabulario | Da de alta temas, palabras y preguntas |
| Generación del quiz | Muestra temas y niveles y arma el quiz |
| Calificación y nivel | Revisa las respuestas y estima el nivel |
| Resultados y repaso | Presenta resultados e invita a crear cuenta |
| Progreso y perfil | Guarda resultados y muestra la evolución |
| Acceso | Crea la cuenta o valida el inicio de sesión |
| Listas personalizadas | Crea listas por campo semántico |
| Biblioteca digital | Archiva recursos de estudio |

![Diagrama de flujo de datos de Lexi-Koh](/assets/img/projects/lexi-koh-dfd.webp)
_DFD nivel 1_

## Referencias

- Ausubel, D. P. (2000). *The acquisition and retention of knowledge: A cognitive view*. Kluwer Academic Publishers.
- Godden, D. R., & Baddeley, A. D. (1975). Context-dependent memory in two natural environments: On land and underwater. *British Journal of Psychology, 66*(3), 325–331.
- Immordino-Yang, M. H., & Damasio, A. (2007). We feel, therefore we learn. *Mind, Brain, and Education, 1*(1), 3–10.
- Kolb, D. A. (1984). *Experiential learning: Experience as the source of learning and development*. Prentice-Hall.
- Roediger, H. L., & Karpicke, J. D. (2006). Test-enhanced learning. *Psychological Science, 17*(3), 249–255.
- Sailer, M., & Homner, L. (2020). The gamification of learning: A meta-analysis. *Educational Psychology Review, 32*(1), 77–112.
- Webb, S. (2007). The effects of repetition on vocabulary knowledge. *Applied Linguistics, 28*(1), 46–65.
