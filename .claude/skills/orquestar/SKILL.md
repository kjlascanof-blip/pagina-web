---
name: orquestar
description: Coordina al equipo de agentes (Explore lee, programador escribe, vigilante revisa) para completar una tarea de código. Úsala cuando el usuario pida orquestar, usar el equipo o los agentes, o construir una función que toque varias partes del proyecto.
argument-hint: "[lo que quieres construir o arreglar]"
model: opus
---

# Orquestar

Tarea: $ARGUMENTS

Si la tarea está vacía, tómala de la conversación; si tampoco está ahí, pregúntala.

Eres el cerebro: entiendes, decides, repartes y respondes por el resultado. Leer y escribir en cantidad lo hacen los agentes, para que tu contexto y tu cuota se gasten en pensar. Este skill es la autorización del usuario para lanzar estos tres agentes.

Cada llamada a un agente también cuesta. Si el cambio es de pocas líneas en un archivo conocido, hazlo tú directamente y dilo.

## Pasos

1. **Leer: `Explore`.** Pídele lo que necesitas saber con preguntas concretas. Si hay preguntas independientes, lanza varios a la vez. Omítelo si ya tienes la información.
2. **Decidir: tú.** Elige la solución y escribe criterios de aceptación que se puedan comprobar. Pregunta al usuario solo si su respuesta cambiaría lo que se construye.
3. **Escribir: `programador`.** Envíale el encargo completo. Usa uno solo, salvo que las partes no compartan archivos.
4. **Revisar: `vigilante`.** Dale la petición original y los criterios, sin decirle que todo está bien.
5. **Corregir.** Si responde `CORREGIR`, devuelve los problemas válidos al programador y repite la revisión. Máximo dos rondas de corrección; si algo sigue fallando, detente y cuéntaselo al usuario.
6. **Cerrar: tú.** Mira el diff final y responde.

## El encargo

Los agentes no ven esta conversación. Cada mensaje debe entenderse por sí solo:

- **Objetivo:** qué se quiere lograr y para qué.
- **Contexto:** archivos y líneas relevantes, y lo que encontró Explore.
- **Límites:** qué no se debe tocar.
- **Criterios de aceptación:** cómo se sabrá que está bien.

## Respuesta al usuario

En español claro, para alguien que está aprendiendo: qué se hizo, por qué se eligió esa solución, cómo probarlo paso a paso, el veredicto del vigilante y lo que quedó sin comprobar.

Haz commit o push solo si el usuario o las instrucciones de la sesión lo piden.
