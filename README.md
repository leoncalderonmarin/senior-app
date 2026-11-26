# Senior App

**Ayuda y localización para adultos mayores con un solo gesto o un comando de voz.**

> **Estado del proyecto: ⏸️ EN PAUSA** — ver la sección [Estado del proyecto](#estado-del-proyecto-en-pausa) antes de asumir que hay una app en desarrollo.

---

## El problema

Para muchos adultos mayores, el teléfono inteligente es una barrera justo en el momento en que más lo necesitan:

- Las pantallas son pequeñas, los textos diminutos y los menús profundos.
- Teclear, buscar un contacto o abrir una aplicación concreta exige pasos que, bajo estrés, dolor o una caída, simplemente no se pueden dar.
- Cuando ocurre una emergencia —una caída en casa, una desorientación en la calle, un malestar repentino— lo único que la persona puede hacer de forma realista es **una sola acción simple**: tocar un botón enorme o decir una frase.

Si pedir ayuda requiere más que eso, la ayuda llega tarde o no llega.

## Para quién es

- **El adulto mayor**, que vive solo o pasa parte del día sin compañía y necesita una forma infalible de avisar «necesito ayuda» y de que su familia sepa dónde está.
- **Su familia**, que hoy depende de que el adulto mayor conteste una llamada o sepa compartir su ubicación por WhatsApp — dos cosas que en una emergencia real suelen fallar.

## La función principal

Una sola: **pedir ayuda y compartir la ubicación con la familia, con un solo gesto o un solo comando de voz.**

1. El adulto mayor toca **un botón enorme** en pantalla (o pronuncia una frase corta, por ejemplo «necesito ayuda»).
2. La app confirma por voz que la alerta salió — sin exigirle leer nada.
3. La familia recibe de inmediato una alerta con la ubicación actual.
4. Si el adulto mayor no puede ni tocar la pantalla, el comando de voz debe bastar.

Todo lo demás (historial, ajustes, contactos adicionales) es secundario y nunca puede estorbar a esa función.

## Principios de diseño

Estos principios no son negociables; cada decisión de diseño se mide contra ellos:

1. **Tipografía grande y contraste alto.** Nada de texto pequeño: si no se lee a un brazo de distancia, no va.
2. **Cero menús profundos.** La acción principal está en la primera pantalla, sin navegar. Máximo un toque para pedir ayuda.
3. **Confirmación por voz.** El sistema habla: «Ya avisé a tu familia». El adulto mayor no debe tener que interpretar iconos ni leer mensajes.
4. **Tolerancia a errores.** Un toque accidental no debe disparar una falsa alarma imposible de cancelar, pero cancelar debe ser tan fácil como pedir ayuda (botón igualmente grande, con unos segundos de margen y aviso por voz). Ningún error del usuario puede dejar el sistema «atorado» en una pantalla sin salida clara.
5. **Nada de contraseñas ni registros en el uso diario.** La configuración la hace una sola vez un familiar; el adulto mayor solo usa el botón o su voz.
6. **Funciona con el teléfono bloqueado en lo posible.** La vía de voz (asistente del sistema) es prioritaria precisamente porque no exige desbloquear ni buscar nada.

## Estado del proyecto: EN PAUSA

El proyecto está **en pausa por decisión deliberada**, no por abandono.

### Por qué la pausa

La plataforma objetivo es iPhone, y Apple restringe por seguridad varias capacidades que esta app necesitaría: acceso a la ubicación en segundo plano, automatizaciones que se disparen sin intervención, acciones con el teléfono bloqueado, entre otras. Esos bloqueos hacen que una app de terceros luche contra el sistema justo en los momentos críticos.

Al mismo tiempo, la **nueva versión de Siri** (junto con Atajos/Shortcuts) promete permitir que el adulto mayor interactúe por voz con los recursos del propio sistema —llamar a un contacto, compartir la ubicación, enviar un mensaje— sin abrir ninguna app y sin pelear con esos bloqueos, porque Siri *es* el sistema.

### La hipótesis a validar

> **Si Siri (con Atajos) permite que un adulto mayor real, sin ayuda, pida ayuda y comparta su ubicación con su familia de forma confiable, entonces la función principal de Senior App ya la resuelve el propio iPhone y construir la app completa sería innecesario.**

Antes de escribir la app, hay que correr **pruebas con adultos mayores reales** usando Siri. El plan de pruebas está en [`docs/pruebas-siri.md`](docs/pruebas-siri.md).

### Criterios de decisión

| Resultado de las pruebas | Decisión |
|---|---|
| Siri resuelve los escenarios clave (pedir ayuda por voz, compartir ubicación, llamar al contacto) sin ayuda y en el primer o segundo intento | **No se construye la app.** Se documenta la configuración de Siri/Atajos recomendada para la familia y el proyecto se cierra como validación. |
| Siri resuelve lo básico pero falla en algo concreto y acotado (p. ej. la confirmación por voz a la familia, o el registro de que la alerta fue recibida) | **Se construye solo el complemento** que cubra ese hueco, apoyado en Siri para el resto. |
| Siri falla de forma sistemática en los escenarios clave (no entiende las frases, exige desbloquear, los adultos mayores no lo logran sin ayuda) | **Se construye la app** con la estructura de este repositorio, asumiendo los planes B por cada bloqueo de iOS documentados en [`docs/diseno.md`](docs/diseno.md). |

Mientras esas pruebas no se corran, **no se escribe código de la app**: este repositorio contiene la descripción, el diseño y la estructura listos para retomar el proyecto en cualquiera de los tres escenarios.

## Estructura del repositorio

```
senior-app/
├── app/          Pantallas de la app (ayuda, confirmación, ajustes mínimos)
├── servicios/    Ubicación, contactos de emergencia y notificaciones
├── voz/          Intenciones y frases para Siri / Atajos
├── servidor/     Recepción de ubicación y alertas (patrón del servidor GPS previo)
└── docs/         Diseño, plan de pruebas con Siri y explicación de la estructura
```

El detalle de cada carpeta está en [`docs/estructura.md`](docs/estructura.md), la arquitectura propuesta en [`docs/diseno.md`](docs/diseno.md) y el plan de pruebas en [`docs/pruebas-siri.md`](docs/pruebas-siri.md).

## Experiencia previa del autor

Senior App no parte de cero: su autor ya construyó y opera **TAOS**, una plataforma de gestión de flotas con rastreo GPS en tiempo real, alertas y notificaciones automatizadas. El componente de servidor de Senior App reutiliza el patrón ya probado de ese servidor GPS (recepción de posiciones, registro y aviso inmediato), adaptado de «¿dónde está cada vehículo de la flota?» a «¿dónde está mi familiar y está bien?».

## Autor

**Leon Einar Calderón Marín** — desarrollador full stack (Node.js · Express · JavaScript · React · React Native).
