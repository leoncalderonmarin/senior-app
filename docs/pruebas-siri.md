# Plan de pruebas con adultos mayores — ¿puede Siri sustituir a la app?

## Objetivo

Validar o descartar la hipótesis del proyecto **antes de construir la app**:

> Si un adulto mayor real puede, usando solo la **nueva versión de Siri** (con Atajos/Shortcuts), pedir ayuda, compartir su ubicación y llamar a su contacto de emergencia **sin ayuda de nadie** y de forma confiable, entonces la función principal de Senior App ya la resuelve el propio iPhone y la app no se construye (o se construye solo un complemento).

## Participantes y condiciones

- **Adultos mayores reales**, usuarios típicos del producto: personas que viven solas o pasan horas sin compañía, con su propio iPhone y su nivel real de familiaridad con él (no se les entrena antes: se prueba lo que el sistema ofrece «de fábrica»).
- **Un familiar** recibe las alertas en su teléfono, como ocurriría en el uso real.
- **Configuración previa (una sola vez, hecha por el facilitador):** contacto de emergencia definido, Atajo creado si la prueba lo requiere, permisos de ubicación para Siri/Atajos aceptados. Esto reproduce lo que en el producto haría un familiar al instalarlo.
- Cada escenario se intenta en un ambiente cotidiano (casa del participante), con el teléfono en su estado normal: **bloqueado y guardado donde suela estar** (bolsa, mesa, bolsillo), no en la mano y desbloqueado.
- El facilitador observa y anota; **no ayuda** salvo que el participante se bloquee por completo, y en ese caso se registra como «no lo logró sin ayuda».

## Escenarios

### Escenario 1 — Pedir ayuda por voz

- **Situación simulada:** «Te sientes mal. Sin levantarte ni buscar el teléfono con la vista, pide ayuda con tu voz.»
- **Lo que se prueba:** invocar a Siri con el teléfono bloqueado, decir una frase natural de auxilio, y que el sistema ejecute la acción prevista (disparar el Atajo / avisar al contacto).
- **Se observa:** si Siri se activa a la primera, si entiende la frase tal como la persona la dice (no una frase memorizada de memoria), si pide desbloquear el teléfono en algún paso, si exige confirmaciones que la persona no entiende.

### Escenario 2 — Compartir la ubicación con la familia

- **Situación simulada:** «Estás en la calle y no sabes bien dónde estás. Haz que tu familia reciba tu ubicación.»
- **Lo que se prueba:** que la ubicación salga del teléfono del adulto mayor y **llegue** al teléfono del familiar en un formato que este entienda (mapa o enlace), sin que el adulto mayor tenga que abrir Mensajes/WhatsApp y adjuntar nada a mano.
- **Se observa:** cuántos pasos y diálogos del sistema aparecen en el camino, si alguno requiere leer texto pequeño o tomar decisiones técnicas («¿permitir que Atajos acceda a…?»), y si el familiar recibe algo accionable.

### Escenario 3 — Llamar al contacto de emergencia

- **Situación simulada:** «No te sientes bien y quieres hablar directamente con [contacto]. Llámalo con tu voz.»
- **Lo que se prueba:** la llamada por voz de principio a fin: invocación, reconocimiento del nombre del contacto, confirmación y llamada en curso.
- **Se observa:** si Siri confunde el contacto con otro de nombre parecido, si la confirmación que pide es comprensible, y si la persona se da cuenta de que la llamada realmente se hizo.

## Qué se observa en todos los escenarios

- **Comprensión:** ¿la persona entiende qué pasó? (¿sabe si su ayuda fue enviada o no?)
- **Confianza:** al terminar, ¿cree que el sistema funcionó? ¿lo intentaría en una emergencia real?
- **Errores del sistema:** diálogos de permisos, peticiones de desbloqueo, confirmaciones ambiguas, frases no reconocidas.
- **Errores de la persona:** olvida la frase exacta, habla demasiado bajo/lejos, se pone nerviosa — todo eso es información de diseño, no «culpa» del participante.
- **Condición realista:** se repite al menos un escenario con el teléfono bloqueado y a distancia (otra habitación o a unos metros), que es como estaría en una caída real.

## Métricas simples

Sin aparatos ni estadística compleja; por participante y escenario se registra:

| Métrica | Cómo se anota |
|---|---|
| **¿Lo logró sin ayuda?** | Sí / No (la ayuda del facilitador cuenta como No) |
| **¿En cuántos intentos?** | Número de veces que tuvo que repetir la frase o reiniciar el flujo hasta lograrlo |
| **¿Llegó la alerta/ubicación/llamada al familiar?** | Sí / No, verificado en el teléfono del familiar |
| **¿Entendió que funcionó?** | Sí / No, preguntándole al terminar |
| **Bloqueos del sistema encontrados** | Texto libre: cada diálogo, permiso o exigencia de desbloqueo que apareció |

## Tabla de decisión

Al cerrar las pruebas, se decide con esta tabla (es la misma del README):

| Resultado | Decisión |
|---|---|
| Los tres escenarios se logran **sin ayuda**, en el **primer o segundo intento**, con el teléfono bloqueado, y la familia recibe todo correctamente | **La app NO se construye.** Siri + Atajos cubren la función principal. Se documenta la guía de configuración para familias y el proyecto se cierra como validación exitosa. |
| Los escenarios básicos funcionan, pero aparece **un hueco concreto y acotado** (p. ej.: no hay confirmación clara para el adulto mayor de que la alerta llegó; no queda registro de las alertas; la ubicación llega en un formato que la familia no entiende) | **Se construye SOLO el complemento** que cubra ese hueco (probablemente el servidor de registro/confirmación y/o una pantalla mínima), apoyado en Siri para todo lo demás. |
| Uno o más escenarios clave **fallan de forma sistemática**: Siri no entiende las frases de los participantes, exige desbloquear, los diálogos de permisos detienen el flujo, o la mayoría no lo logra sin ayuda | **Se construye la app completa** con la estructura de este repositorio, aplicando los planes B por bloqueo documentados en `diseno.md`. |

## Registro de resultados

*(Sección para llenar cuando se corran las pruebas: fecha, participantes —sin datos personales sensibles—, resultados por escenario según las métricas y la decisión tomada.)*

| Fecha | Escenario | ¿Sin ayuda? | Intentos | ¿Llegó a la familia? | Bloqueos observados |
|---|---|---|---|---|---|
| — | — | — | — | — | *(pendiente: pruebas aún no realizadas)* |
