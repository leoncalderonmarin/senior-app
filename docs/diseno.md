# Diseño y arquitectura propuesta — Senior App

Documento de diseño. El proyecto está **en pausa** (ver el README): este diseño describe lo que se construiría si las pruebas con Siri concluyen que la app —o un complemento— es necesaria. Nada de lo aquí descrito está implementado todavía.

---

## 1. Arquitectura propuesta

Tres piezas: el teléfono del adulto mayor, un servidor ligero y el teléfono de la familia.

```
┌─────────────────────────────┐
│  TELÉFONO DEL ADULTO MAYOR  │
│                             │
│  ┌───────────────────────┐  │
│  │  App (React Native)   │  │
│  │  · Botón de ayuda     │  │
│  │  · Confirmación x voz │  │
│  └──────────┬────────────┘  │
│             │               │
│  ┌──────────▼────────────┐  │
│  │  Servicios            │  │
│  │  · Ubicación (GPS)    │  │
│  │  · Contactos emerg.   │  │
│  │  · Notificaciones     │  │
│  └──────────┬────────────┘  │
│             │               │
│  ┌──────────▼────────────┐  │
│  │  Voz: Siri / Atajos   │  │
│  │  «necesito ayuda»     │  │
│  └──────────┬────────────┘  │
└─────────────┼───────────────┘
              │  HTTPS (alerta + ubicación)
              ▼
┌─────────────────────────────┐
│  SERVIDOR (patrón GPS)      │
│  · Recibe alertas           │
│  · Registra ubicación       │
│  · Reenvía a la familia     │
│  · Confirma recepción       │
└─────────────┬───────────────┘
              │  Notificación push / mensaje
              ▼
┌─────────────────────────────┐
│  TELÉFONO DE LA FAMILIA     │
│  · Alerta con sonido        │
│  · Mapa con la ubicación    │
│  · Botón «llamar» directo   │
└─────────────────────────────┘
```

### Piezas

| Pieza | Responsabilidad | Notas |
|---|---|---|
| **App (React Native)** | Pantalla principal con el botón de ayuda, pantalla de confirmación y ajustes mínimos configurados una sola vez por un familiar. | Una sola app para iOS (objetivo) y Android, reutilizando la experiencia previa del autor con React Native. |
| **Servicios en el teléfono** | Obtener la ubicación al momento de la alerta, mantener la lista corta de contactos de emergencia y gestionar las notificaciones locales. | La ubicación se pide **al disparar la alerta**, no como rastreo continuo: menos batería, menos permisos, menos fricción con iOS. |
| **Voz (Siri / Atajos)** | Permitir disparar la ayuda con una frase, incluso con el teléfono bloqueado. | Es también la pieza bajo validación: si Siri por sí sola resuelve el flujo completo, la app podría no construirse (ver `pruebas-siri.md`). |
| **Servidor** | Recibir la alerta con la ubicación, registrarla con fecha y hora, reenviarla a la familia y devolver confirmación. | Reutiliza el patrón del servidor GPS ya operado por el autor en TAOS (recepción de posiciones y aviso inmediato), en una instancia ligera tipo Render. |

---

## 2. Flujo completo: «el adulto mayor pide ayuda»

```
Adulto mayor                Teléfono / Siri            Servidor                Familia
     │                            │                        │                      │
     │ 1. Toca el botón enorme    │                        │                      │
     │    — o dice en voz alta:   │                        │                      │
     │    «necesito ayuda»        │                        │                      │
     ├───────────────────────────►│                        │                      │
     │                            │ 2. Obtiene ubicación   │                      │
     │                            │    actual (GPS)        │                      │
     │                            ├───────────────────────►│                      │
     │                            │ 3. Alerta + ubicación  │ 4. Registra y        │
     │                            │    + hora              │    reenvía           │
     │                            │                        ├─────────────────────►│
     │                            │                        │    🔔 Alerta con     │
     │                            │                        │       sonido + mapa  │
     │ 5. Voz: «Ya avisé a tu     │◄───────────────────────┤ 5. Confirmación de   │
     │    familia. Están en       │    confirmación        │    recepción         │
     │    camino.»                │                        │                      │
     │                            │                        │ 6. La familia puede  │
     │◄───────────────────────────────────────────────────────────────────────────┤
     │         llamar de vuelta con un solo toque desde la alerta                │
```

Pasos, con las decisiones de diseño que los sostienen:

1. **Disparo con una sola acción.** Botón enorme en la primera pantalla, o frase de voz. Nada de desbloquear → buscar la app → navegar: si la vía es el botón, la app debe abrirse en la pantalla de ayuda; si la vía es la voz, Siri/Atajos dispara el flujo sin abrir pantallas.
2. **Ubicación al momento.** Se toma la posición actual en ese instante. Si el GPS tarda o falla, se envía la alerta igualmente con la última ubicación conocida y se marca como aproximada: **la alerta nunca se bloquea esperando un dato perfecto**.
3. **Envío con reintento silencioso.** Si no hay red en ese momento, la alerta se guarda y se reintenta sola; el adulto mayor no ve errores técnicos.
4. **Registro y reenvío en el servidor.** El servidor guarda la alerta (quién, cuándo, dónde) y la reenvía de inmediato a los contactos de emergencia.
5. **Confirmación por voz al adulto mayor.** Solo cuando el servidor confirma la recepción, el teléfono dice en voz alta que la familia ya fue avisada. Si la confirmación no llega, se le dice con palabras simples y se ofrece llamar directamente al contacto principal.
6. **Respuesta de la familia en un toque.** La alerta que recibe la familia trae la ubicación en un mapa y un botón para llamar de vuelta sin buscar el número.

### Casos borde contemplados

- **Toque accidental:** tras disparar, hay una ventana breve (con cuenta regresiva hablada y en tipografía grande) para cancelar con un botón igualmente grande. Si no se cancela, la alerta sale.
- **Sin batería de datos / sin señal:** la alerta queda encolada en el teléfono y sale en cuanto haya conexión; además, la frase de voz puede configurarse para **llamar** directamente al contacto principal como respaldo.
- **Ubicación denegada por el sistema:** la alerta se envía sin ubicación, avisando a la familia de esa limitación, y se guía al familiar (no al adulto mayor) para corregir el permiso en la configuración inicial.

---

## 3. Permisos de iOS necesarios y bloqueos conocidos

Apple protege estas capacidades por seguridad; cada una tiene un bloqueo conocido y un plan B. Esta tabla es el corazón técnico del diseño — y la razón de que el proyecto valide primero a Siri, que como parte del sistema no sufre varios de estos bloqueos.

| Capacidad / permiso | Para qué se necesita | Bloqueo conocido en iOS | Plan B |
|---|---|---|---|
| **Ubicación al usar la app** («When In Use») | Tomar la posición al momento de la alerta. | Es el permiso más alcanzable, pero el adulto mayor puede denegarlo sin entender el diálogo del sistema. | La configuración inicial la hace un familiar, con una guía paso a paso. La app detecta el permiso denegado y lo explica en la pantalla de ajustes con palabras simples. |
| **Ubicación en segundo plano** («Always») | Localización sin abrir la app / rastreo continuo. | iOS lo escalona: primero pide «al usar», y «Always» llega después, con recordatorios periódicos al usuario («la app ha usado tu ubicación…») que pueden asustar a un adulto mayor y llevarlo a desactivarlo. | **No depender de él.** El diseño pide la ubicación solo al disparar la alerta. Si se requiere localización pasiva, se evalúa la vía de Siri/Atajos o «Compartir mi ubicación» de Apple (Buscar / Find My), que ya trae el permiso resuelto por el sistema. |
| **Acciones con el teléfono bloqueado** | Pedir ayuda sin desbloquear. | Una app de terceros no puede garantizar interacción completa desde la pantalla bloqueada; varias acciones exigen desbloquear primero. | La vía principal con el teléfono bloqueado es **Siri** («Oye Siri, necesito ayuda»), que sí opera bloqueado según la configuración del usuario. El botón de la app queda como vía con el teléfono en uso. |
| **Automatizaciones en segundo plano** | Enviar la alerta sin pasos manuales extra. | iOS limita lo que una app puede ejecutar en segundo plano (tareas diferidas, cierres por batería, confirmaciones obligatorias en algunas automatizaciones de Atajos que piden «preguntar antes de ejecutar»). | Diseñar el flujo para que **todo ocurra en primer plano o por voz**, sin depender de procesos en segundo plano. En Atajos, preferir acciones que no exijan confirmación y probarlas tal cual en las pruebas con usuarios. |
| **Notificaciones críticas / sonido de alerta en la familia** | Que la alerta despierte o interrumpa al familiar aunque su teléfono esté en silencio o en «No molestar». | Las alertas críticas (Critical Alerts) requieren un permiso especial de Apple (*entitlement*) que se concede solo a categorías justificadas; un tono de notificación normal puede quedar silenciado. | Sin ese permiso: notificación de alta prioridad + **llamada o mensaje de respaldo** si la alerta no se confirma como vista en unos minutos (escalación automática desde el servidor). |
| **Contactos y llamadas** | Llamar al contacto de emergencia / que la familia llame de vuelta. | El acceso a contactos exige permiso; las apps no pueden realizar llamadas sin pasar por la interfaz del sistema. | Los contactos de emergencia se capturan dentro de la app (2–3 personas, configurados por un familiar), sin pedir acceso a toda la agenda. La llamada de vuelta se hace con el marcador del sistema desde la alerta. |
| **Micrófono / reconocimiento de voz** | Comandos de voz dentro de la app. | Permiso propio y procesamiento sujeto a las reglas de SiriKit/ Speech. | Preferir la voz **del sistema** (Siri/Atajos) sobre un reconocedor propio: menos permisos, funciona bloqueado y es justo la hipótesis que se está validando. |

---

## 4. Decisiones de diseño resumidas

1. **Ubicación bajo demanda, no rastreo continuo** — menos permisos, menos batería, menos fricción con iOS.
2. **La voz del sistema es la vía crítica; el botón es la vía visible.** Ambas disparan el mismo flujo.
3. **El servidor confirma; el teléfono lo dice en voz alta.** El adulto mayor nunca se queda con la duda de si su alerta llegó.
4. **La configuración es tarea de la familia, una sola vez.** El uso diario del adulto mayor es: un toque o una frase.
5. **Ningún dato perfecto bloquea la alerta.** Sin GPS fino, sin red o sin un permiso, la ayuda sale igual, degradada pero sale.

---

## 5. Relación con las pruebas de Siri

Este diseño es el **plan de construcción si Siri no basta**. Las pruebas descritas en `pruebas-siri.md` determinan cuál de estas tres salidas aplica: no construir nada, construir solo un complemento (probablemente alrededor de la confirmación y el registro en el servidor), o construir la app completa asumiendo los planes B de la tabla anterior.
