# Estructura del proyecto — qué vive en cada carpeta

El proyecto está **en pausa**: las carpetas existen con archivos `.gitkeep` como marcadores de posición. Este documento explica qué contendrá cada una **cuando el proyecto se reanude** — ya sea como app completa o solo como el complemento que las pruebas con Siri dejen ver que hace falta (ver `pruebas-siri.md`).

```
senior-app/
├── app/
│   ├── ayuda/
│   ├── confirmacion/
│   └── ajustes/
├── servicios/
│   ├── ubicacion/
│   ├── contactos-emergencia/
│   └── notificaciones/
├── voz/
│   ├── intenciones/
│   └── frases/
├── servidor/
├── docs/
├── package.json
└── README.md
```

---

## `app/` — Pantallas de la aplicación (React Native)

Lo que el adulto mayor ve y toca. Regla de oro: la pantalla de ayuda es la primera y prácticamente la única que importa.

- **`app/ayuda/`** — La pantalla principal: el botón enorme de «Necesito ayuda», visible al abrir la app, sin nada que lo tape ni menús antes. Aquí vivirá también la ventana de cancelación con cuenta regresiva hablada para toques accidentales.
- **`app/confirmacion/`** — La pantalla (y la voz) de confirmación: «Ya avisé a tu familia», con el estado de la alerta en palabras simples y tipografía grande. Si la alerta no se confirma, aquí se ofrece la llamada directa al contacto principal.
- **`app/ajustes/`** — Ajustes mínimos, pensados para que los configure **un familiar una sola vez**: contactos de emergencia, frase de voz elegida y revisión de permisos. Nada de opciones avanzadas ni pantallas de cuenta.

## `servicios/` — Lógica del teléfono, sin interfaz

El código que hace el trabajo pesado detrás de las pantallas, separado para poder probarlo y reutilizarlo desde la vía de voz.

- **`servicios/ubicacion/`** — Obtener la ubicación actual al momento de la alerta (con su respaldo de última ubicación conocida), con el manejo de permisos y de los casos en que iOS la niega o tarda.
- **`servicios/contactos-emergencia/`** — La lista corta de contactos (2–3 personas) que reciben las alertas, su orden de prioridad y la lógica de escalación si nadie confirma recepción.
- **`servicios/notificaciones/`** — Notificaciones locales del teléfono: avisos al propio adulto mayor y la gestión de la confirmación hablada cuando el servidor responde.

## `voz/` — Interacción por voz (Siri / Atajos)

La pieza que hoy está bajo validación y que, incluso si se construye la app, seguirá siendo la vía principal con el teléfono bloqueado.

- **`voz/intenciones/`** — Las intenciones (*intents*) y acciones de Atajos que la app expondría a Siri: «pedir ayuda», «avisar que estoy bien», «llamar a mi contacto». Aquí vivirán sus definiciones y el código que las conecta con `servicios/`.
- **`voz/frases/`** — Las frases exactas que se le enseñarán al adulto mayor y las variantes que el sistema debe reconocer («necesito ayuda», «llama a mi hijo», «estoy perdido»). Incluye las notas de las pruebas: qué frases dijeron espontáneamente los participantes y cuáles entendió Siri.

## `servidor/` — Recepción de ubicación y alertas

El componente de servidor, deliberadamente ligero, que reutiliza el patrón del servidor GPS que el autor ya opera en TAOS (recepción de posiciones, registro y aviso inmediato).

Cuando se reanude, aquí vivirá:

- El *endpoint* que recibe la alerta con la ubicación, la hora y la identidad del teléfono que la envió.
- El registro histórico de alertas (quién pidió ayuda, cuándo, dónde y si la familia confirmó).
- El reenvío inmediato a los contactos de emergencia (notificación/mensaje) y la confirmación de vuelta al teléfono del adulto mayor.
- La escalación: si ningún familiar confirma en unos minutos, avisar al siguiente contacto.

## `docs/` — Documentación

- **`diseno.md`** — Arquitectura propuesta, flujo completo de la alerta, permisos de iOS con sus bloqueos conocidos y el plan B de cada uno.
- **`pruebas-siri.md`** — Plan de pruebas con adultos mayores, métricas y tabla de decisión app sí / no / complemento.
- **`estructura.md`** — Este documento.

## Raíz del repositorio

- **`README.md`** — Descripción del proyecto, su estado (en pausa) y los criterios de decisión.
- **`package.json`** — Marcador mínimo del proyecto. Sin dependencias instaladas: el *stack* planeado (React Native) está anotado como referencia, no como dependencia activa, porque el proyecto está en pausa.
- **`.gitignore`** — Ignorados estándar de React Native / Node, listos para cuando empiece el código.
