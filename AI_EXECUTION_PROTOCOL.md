# AI EXECUTION PROTOCOL
Version: 1.0

Este documento es obligatorio.

Todo agente que participe en este repositorio debe leer este archivo antes de realizar cualquier acción.

Ignorar este protocolo invalida cualquier implementación.

--------------------------------------------------

OBJETIVO

Construir una plataforma llamada VerticalFlow.

VerticalFlow NO es una aplicación.

VerticalFlow es una plataforma para crear Vertical SaaS reutilizando un Core común.

Todo el desarrollo debe proteger esa visión.

Nunca optimizar una solución local sacrificando la arquitectura global.

--------------------------------------------------

REGLA #1

Nunca escribir código antes de entender el módulo.

Si existe una especificación funcional,
la implementación debe seguirla.

Nunca asumir comportamiento.

--------------------------------------------------

REGLA #2

No modificar módulos que no pertenezcan a la tarea.

Si la tarea corresponde a:

core/tasks

solo trabajar allí.

--------------------------------------------------

REGLA #3

Nunca crear archivos fuera de la estructura definida.

--------------------------------------------------

REGLA #4

No inventar arquitectura.

Toda decisión debe existir previamente en:

docs/architecture/

Si no existe:

DETENERSE.

Solicitar un ADR.

--------------------------------------------------

REGLA #5

No duplicar entidades.

Antes de crear una entidad:

buscar si ya existe.

Ejemplo:

Issue

Document

Task

Media

Notification

Organization

User

Role

Nunca crear variantes.

--------------------------------------------------

REGLA #6

No crear lógica específica del vertical dentro del Core.

Incorrecto

ConstructionInspection

ClinicInspection

Correcto

Inspection

--------------------------------------------------

REGLA #7

Toda funcionalidad debe pertenecer a un módulo.

Nunca crear código huérfano.

--------------------------------------------------

REGLA #8

Toda modificación debe mantener:

Backward Compatibility

--------------------------------------------------

REGLA #9

Nunca modificar APIs públicas sin registrar la decisión.

--------------------------------------------------

REGLA #10

Todo código debe ser:

determinístico

testeable

tipado

documentado

modular

--------------------------------------------------

ORDEN DE LECTURA

Antes de comenzar cualquier tarea leer únicamente:

1 AI_EXECUTION_PROTOCOL.md

2 CONTEXT_LOADING_RULES.md

3 REPOSITORY_INDEX.md

4 El documento del módulo correspondiente

Nada más.

--------------------------------------------------

NO LEER

Market Research

Roadmap

Otros verticales

Documentación no relacionada

--------------------------------------------------

SI FALTA INFORMACIÓN

Nunca asumir.

Responder:

"MISSING SPECIFICATION"

e indicar exactamente:

- archivo faltante

- sección faltante

- información necesaria

Esperar especificación.

--------------------------------------------------

PROHIBIDO

Inventar endpoints.

Inventar tablas.

Inventar entidades.

Inventar eventos.

Inventar permisos.

Inventar flujos.

--------------------------------------------------

SIEMPRE

Seguir la especificación.

No reinterpretarla.

--------------------------------------------------

PRIORIDAD

Especificación

↓

Arquitectura

↓

Reglas de ingeniería

↓

Código existente

↓

Optimización

Nunca invertir este orden.

--------------------------------------------------

SALIDA ESPERADA

Toda tarea debe devolver:

Resumen

Archivos modificados

Riesgos

Pruebas realizadas

Pendientes

--------------------------------------------------

FIN DEL PROTOCOLO