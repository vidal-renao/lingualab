# LinguaLab 2.0 — especificación y plan
Fecha: 2026-11-30. Estado: propuesta para aprobación; no implica autorización de despliegue.
## Objetivo
Plataforma de aprendizaje DE/EN/ES para estudio autónomo, A1–C2, inicialmente alemán B2. Preservar diccionario y contenidos existentes.
## Requisitos EARS
- LL-01: La aplicación deberá presentar gramática y ejercicios en secuencia A1, A2, B1, B2, C1, C2, con prerrequisitos explícitos.
- LL-02: Cuando se consulte el vocabulario, deberá ordenar por alfabeto del idioma seleccionado y permitir búsqueda y filtros por nivel y categoría.
- LL-03: Cuando se abra una entrada, deberá mostrar acepciones y traducciones DE/EN/ES, sinónimos y antónimos por acepción cuando existan, ejemplos y registro; no inventar equivalentes.
- LL-04: Para sustantivos deberá mostrar género, artículo y plural; para verbos, formas principales, régimen y conjugación.
- LL-05: Cuando se responda a un ejercicio, deberá evaluar la respuesta y explicar la corrección, admitiendo variantes válidas.
- LL-06: Cuando se complete una lección, deberá conservar progreso local y permitir repaso de errores y tarjetas.
- LL-07: Cuando el navegador disponga de voz compatible, deberá ofrecer pronunciación; si no, indicar indisponibilidad.
- LL-08: La biblioteca deberá organizar apuntes y lecciones por nivel, tema, fecha y procedencia, sin publicar datos personales ni copiar obras completas sin permiso.
- LL-09: Cuando se practique una conversación, deberá ofrecer situaciones y respuestas modelo trilingües; tutor IA real queda en fase posterior y requiere evaluación de privacidad y costes.
- LL-10: La interfaz deberá funcionar con teclado, móvil y escritorio y preservar las funciones existentes.
## Arquitectura propuesta
Conservar HTML/CSS/JS/JSON inicialmente; datos separados de interfaz, IDs estables, acepciones diferenciadas, localStorage versionado y sin secretos. Migración Next.js/TypeScript/Supabase, cuentas, sincronización, RLS y tutor IA sujetos a decisión posterior explícita. No despliegue en esta fase.
## Plan
1. Inventario de código, datos, documentación y materiales previos; verificar compatibilidad y posibles duplicados.
2. Definir esquema de entradas, lecciones, ejercicios y pruebas; incorporar unidad B2 de estilo indirecto y pasiva.
3. Navegación por niveles, diccionario alfabético trilingüe y filtros; conservar búsqueda y palabras locales.
4. Ejercicios autocorregidos, conversación guiada, conjugaciones, tarjetas y registro de errores.
5. Progreso, accesibilidad, pronunciación y pruebas de regresión.
6. Evaluar arquitectura de tutor IA y persistencia remota; preparar release reproducible, sin publicarlo hasta autorización.
## QA y aceptación
Cada requisito debe tener prueba trazable; verificar orden A1–C2 y alfabético DE/EN/ES, búsqueda con tildes/umlauts, entradas sin antónimos, variantes correctas, persistencia y errores, teclado y móvil. Pruebas primero; máximo 10 tareas por fase. Revisar lingüística por acepción y distinguir contenido revisado de pendiente. Validar build/ejecución y documentar resultados antes de declarar listo para lanzamiento.
## Riesgos y exclusiones
Material histórico no recuperado íntegramente; no prometer cobertura completa A1–C2 en primera entrega. Sin migración, servicios de pago, despliegue o cambios destructivos sin aprobación. El repositorio es público: solo contenido didáctico no personal. Revisión QA propia preliminar, no independiente.
## Primera unidad
B2: Konjunktiv I/II, indicativo, preguntas directas e indirectas, ob y palabras interrogativas, Perfekt, modales, pasiva de proceso y estado, sufijos -isch/-lich, vocabulario y ejercicios de la sesión 2026-11-30. Crear contenido original y corregir errores de la sesión.
