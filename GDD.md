# Game Design Document (GDD)
## Proyecto: Bullet Heaven Framework

**Versión:** 0.1 — Draft Inicial
**Fecha:** 2026-06-20
**Estado:** En desarrollo conceptual

---

## Tabla de Contenidos

1. [Visión General](#1-visión-general)
2. [Género y Estilo](#2-género-y-estilo)
3. [Diferenciación y Propuesta de Valor](#3-diferenciación-y-propuesta-de-valor)
4. [Referencias e Inspiraciones](#4-referencias-e-inspiraciones)
5. [Plataforma y Motor](#5-plataforma-y-motor)
6. [Estética Visual](#6-estética-visual)
7. [Mecánicas de Juego](#7-mecánicas-de-juego)
8. [Sistemas de Progresión](#8-sistemas-de-progresión)
9. [Diseño de Personajes](#9-diseño-de-personajes)
10. [Diseño de Enemigos](#10-diseño-de-enemigos)
11. [Diseño de Escenarios](#11-diseño-de-escenarios)
12. [Sistema de Armas y Mejoras](#12-sistema-de-armas-y-mejoras)
13. [Loop de Juego](#13-loop-de-juego)
14. [Interfaz de Usuario (UI/UX)](#14-interfaz-de-usuario-uiux)
15. [Audio](#15-audio)
16. [Monetización (tentativo)](#16-monetización-tentativo)
17. [Roadmap de Desarrollo](#17-roadmap-de-desarrollo)
18. [Métricas de Éxito](#18-métricas-de-éxito)

---

## 1. Visión General

### Resumen Ejecutivo

Un juego de tipo **Bullet Heaven / Horde Survival** con vista isométrica 2D donde el jugador controla a un personaje que debe sobrevivir oleadas infinitas de enemigos. El ataque es automático/semi‑automático, poniendo el foco en el movimiento táctico, la construcción de builds y la optimización de sinergias entre habilidades.

### Pilares de Diseño

| Pilar | Descripción |
|---|---|
| **Accesibilidad** | Controles simples: mover el personaje es suficiente para jugar |
| **Profundidad** | Decenas de combinaciones de armas, pasivas y sinergias |
| **Rejugabilidad** | Cada run es diferente gracias a las elecciones aleatorias de mejoras |
| **Satisfacción visual** | Pantalla llena de proyectiles, efectos y enemigos cayendo |

### Audiencia Objetivo

- Jugadores casuales/mid-core que buscan sesiones cortas (10–30 min).
- Fans de roguelites y juegos de construcción de builds.
- Jugadores de PC y móvil que disfrutan de la progresión incremental.
- Rango de edad: 16–35 años.

---

## 2. Género y Estilo

### Género Principal
**Bullet Heaven / Horde Survival**

> El término "Bullet Heaven" es la inversión del "Bullet Hell": en lugar de esquivar una cantidad abrumadora de proyectiles enemigos, el jugador *genera* esa cantidad abrumadora de proyectiles propios.

### Subgénero
Roguelite (con progresión permanente ligera entre runs).

### Vista y Perspectiva
- **Vista isométrica 2D** — ángulo aproximado de 45°.
- Sprites 2D animados sobre un tilemap isométrico.
- Sensación de profundidad mediante capas (layers) y sombreado.

### Tono y Atmósfera
- Oscuro, fantasioso y con toques de humor negro.
- Estética inspirada en el género dark fantasy retro (Diablo I/II, Castlevania).
- Paleta de colores: tonos oscuros con contrastes brillantes en efectos de partículas.

---

## 3. Diferenciación y Propuesta de Valor

### ¿Por qué este juego?

| Característica | Vampire Survivors | Brotato | **Este juego** |
|---|---|---|---|
| Ataque automático | Sí | Parcial | **Sí** |
| Vista isométrica | No (top-down) | No (top-down) | **Sí** |
| Runs cortos | No (30+ min) | Sí (~5 min) | **Sí (10–30 min)** |
| Estética retro | Pixel art | Pixel art | **Sprites animados** |
| Sinergias de build | Básicas | Avanzadas | **Avanzadas** |

### Diferenciadores Clave

1. **Vista isométrica**: otorga mayor sensación de inmersión y dinamismo visual que la vista top-down clásica del género.
2. **Sinergias profundas**: el sistema de armas y mejoras está diseñado con combinaciones específicas que se potencian entre sí, incentivando la experimentación.
3. **Runs escalables**: el jugador puede configurar la duración aproximada del run (modo express 10 min / modo estándar 20 min / modo maratón 30+ min).
4. **Progresión meta**: desbloqueables permanentes entre runs (personajes, armas iniciales, escenarios) que mantienen la motivación a largo plazo.

---

## 4. Referencias e Inspiraciones

### Referencias Directas

#### Vampire Survivors *(Poncle, 2022)*
- **Qué tomar:** Core loop de movimiento + ataque automático, progresión de experiencia/nivel, oleadas escalables.
- **Qué evitar:** Vista top-down plana, arte minimalista.
- **Lección clave:** La simplicidad de controles no limita la profundidad; el sistema de mejoras *es* el juego.

#### Brotato *(Blobfish, 2023)*
- **Qué tomar:** Runs cortos y frenéticos, gran variedad de armas, menú de tienda entre oleadas, builds con identidad propia.
- **Qué evitar:** Estética muy minimalista.
- **Lección clave:** El ritmo rápido mantiene al jugador enganchado y reduce la fatiga de runs largas.

#### Halls of Torment *(Chasing Carrots, 2023)*
- **Qué tomar:** Estética retro oscura tipo Diablo, vista isométrica, sensación de atmósfera densa.
- **Qué evitar:** Curva de dificultad pronunciada para nuevos jugadores.
- **Lección clave:** El arte retro de calidad eleva exponencialmente la percepción del producto.

#### Nunholy / Wedding Witch
- **Qué tomar:** Ambientación oscura/adulta, personajes con personalidad fuerte.
- **Lección clave:** Una ambientación coherente y adulta puede diferenciar en un mercado saturado.

### Referencias Secundarias

- **20 Minutes Till Dawn** — sistema de mejoras ramificado.
- **Soulstone Survivors** — variedad de habilidades activas y pasivas.
- **Path of Exile** — referencia de complejidad en builds (aspiracional, no literal).

---

## 5. Plataforma y Motor

### Motor de Desarrollo
**Unity 2022 LTS** (o versión LTS más reciente disponible)

**Justificación:**
- Ecosistema robusto para juegos 2D (Tilemap, Sprite Renderer, Animator).
- Multiplataforma nativa: Windows, Android, iOS con un mismo codebase.
- Asset Store con recursos para prototipar rápidamente.
- Gran comunidad y documentación para el género (Vampire Survivors clones en Unity son comunes).

### Plataformas Objetivo

| Plataforma | Prioridad | Notas |
|---|---|---|
| PC (Windows) | Alta — Primaria | Build de referencia, desarrollo y pruebas |
| Android | Media | Controles táctiles, optimización de rendimiento |
| iOS | Media | App Store submission, certificado Apple |
| PC (Mac/Linux) | Baja | Mediante Unity Build Settings (bajo costo adicional) |

### Especificaciones Técnicas Mínimas (PC)

- **OS:** Windows 10 64-bit
- **CPU:** Intel Core i5 (4ta gen) / AMD equivalente
- **RAM:** 4 GB
- **GPU:** GPU dedicada con soporte DirectX 11
- **Almacenamiento:** ~500 MB

### Especificaciones Móvil

- **Android:** API Level 26+ (Android 8.0)
- **iOS:** iOS 13+
- **RAM mínima:** 2 GB

---

## 6. Estética Visual

### Estilo Artístico
**Pixel Art animado en vista isométrica** con efectos de partículas 2D.

### Paleta de Color

| Categoría | Descripción | Ejemplo de uso |
|---|---|---|
| Fondo/Escenario | Tonos oscuros: grises, negros, azules noche | Suelo, paredes, niebla |
| Personaje jugable | Colores cálidos destacados | Capa roja, armadura dorada |
| Enemigos | Tonos fríos y desaturados | Verdes, morados, grises |
| Efectos | Colores saturados brillantes | Proyectiles naranja, explosiones amarillas |
| UI | Neutros con acentos dorados | HUD, menús |

### Animaciones por Entidad

#### Personaje Jugador
- `idle` — 4 frames, loop
- `walk` — 8 frames por dirección (4–8 direcciones isométricas)
- `attack` — 6 frames (puede omitirse si el ataque es 100% automático)
- `hurt` — 3 frames (flash de daño recibido)
- `death` — 8 frames, sin loop

#### Enemigos (por tipo)
- `walk` — 6–8 frames
- `attack` — 4–6 frames
- `hurt` — 2–3 frames (flash)
- `death` — 6–10 frames

#### Proyectiles / Efectos
- Animaciones de loop simple (2–4 frames)
- Efectos de impacto (4–6 frames, sin loop)

### Diseño de Escenarios (Tilemap)

- Tiles isométricos de **64×32 px** (estándar isométrico).
- Mínimo 3 biomas en versión 1.0: Cripta, Bosque Oscuro, Ruinas.
- Objetos decorativos (props) para dar densidad visual sin afectar gameplay.
- Bordes de mapa con niebla/oscuridad progresiva.

---

## 7. Mecánicas de Juego

### Movimiento del Jugador

- **Esquema:** WASD o joystick analógico (móvil).
- **Vista isométrica:** el input se traduce a movimiento isométrico (rotación de 45°).
- **Velocidad base:** configurable por personaje; modificable por upgrades.
- **Sin dash inicial** (puede desbloquearse como mejora).

### Sistema de Combate

#### Ataque Automático
- El personaje ataca automáticamente al enemigo más cercano (o según lógica del arma).
- No hay botón de ataque; el jugador se enfoca en el movimiento.
- Cada arma tiene su propio cooldown, área de efecto y lógica de targeting.

#### Armas
- El personaje comienza con **1 arma inicial** (definida por el personaje elegido).
- Se pueden equipar hasta **6 armas simultáneas**.
- Las armas se obtienen mediante el sistema de mejoras al subir de nivel.
- Cada arma tiene un **nivel máximo de 5** y puede evolucionar a una forma mejorada.

#### Daño y Defensa
- **HP del jugador:** variable por personaje (base: 100 HP).
- **Reducción de daño:** mediante armadura/objetos pasivos.
- No hay regeneración automática de HP (salvo mejoras específicas).
- **Recogida de corazones:** algunos enemigos dropean orbes de curación al morir.

### Sistema de Oleadas

```
Tiempo 0:00  → Oleada 1: enemigos lentos, baja cantidad
Tiempo 1:00  → Oleada 2: +20% enemigos, primer tipo nuevo
Tiempo 3:00  → Oleada 3: +40% enemigos, enemigos más rápidos
Tiempo 5:00  → Mini-boss: enemigo especial con HP elevado
...
Tiempo N:00  → Jefe final (si aplica modo historia) o escalado infinito
```

**Reglas de escalado:**
- Cada minuto aumenta la cantidad de enemigos en un porcentaje.
- Cada 5 minutos se introduce un nuevo tipo de enemigo.
- Cada 5 minutos aparece un mini-boss o elite.
- El intervalo entre oleadas se reduce gradualmente.

### Recolección de Experiencia

- Los enemigos dropean **gemas de experiencia** (orbs) al morir.
- El jugador recoge los orbs al acercarse (radio de recolección).
- Existe un item de **Mejora de Radio de Recolección** para facilitar la farmeo.
- Al acumular suficiente XP, el personaje **sube de nivel**.

---

## 8. Sistemas de Progresión

### Progresión In-Run (Por Partida)

#### Subida de Nivel
1. Al alcanzar el umbral de XP, el juego se **pausa brevemente**.
2. Se presentan **3 opciones aleatorias** (armas o mejoras pasivas).
3. El jugador elige **1 opción**.
4. El juego continúa.

> La aleatoriedad de las opciones es fundamental para la rejugabilidad. Las opciones se ponderan según el estado actual del build.

#### Categorías de Mejoras
- **Armas nuevas** — añade un arma al arsenal activo.
- **Mejora de arma existente** — sube el nivel de un arma ya equipada (+1 hasta nivel 5).
- **Pasiva de stat** — aumenta estadísticas: velocidad, daño, HP, área, cooldown.
- **Ítem especial** — objetos únicos con efectos fuertes y limitados.

#### Evolución de Armas
- Al llevar un arma al **nivel máximo (5)** y poseer el **ítem pasivo complementario**, el arma evoluciona a una versión mejorada con efectos únicos.

**Ejemplo:**
```
Látigo de Fuego (Nv. 5) + Ítem "Llamas Eternas" → Látigo del Infierno
(Evolución: daño x2, proyectiles en cadena, efecto quemadura)
```

### Progresión Meta (Entre Runs)

#### Moneda Permanente
- Se obtiene al completar runs o alcanzar hitos.
- Se gasta en la **Tienda Permanente** entre partidas.

#### Desbloqueos Permanentes
- Nuevos personajes jugables.
- Armas disponibles desde el inicio de futuras runs.
- Escenarios/biomas adicionales.
- Dificultades adicionales (modo maldición, etc.).

#### Logros y Hitos
- Sobrevivir X minutos por primera vez.
- Completar una evolución de arma.
- Derrotar X enemigos en una partida.
- Cada logro otorga moneda permanente o desbloquea contenido.

---

## 9. Diseño de Personajes

### Estructura de Personaje

Cada personaje tiene:
- **Stats base únicos** (HP, velocidad, daño, área).
- **Arma inicial** exclusiva.
- **Pasiva única** que define su estilo de juego.
- **Historia/Lore** breve (1–2 párrafos).

### Roster Inicial (v1.0) — 3 Personajes

#### Personaje 1: El Cazador de Sombras
| Stat | Valor |
|---|---|
| HP | 80 |
| Velocidad | Alta |
| Daño | Medio |
| Área | Normal |

- **Arma inicial:** Daga Etérea — proyectiles rápidos en dirección del movimiento.
- **Pasiva única:** "Sombra" — después de 3 segundos sin recibir daño, el siguiente golpe recibido se niega.
- **Estilo:** Agresivo/Móvil. Para jugadores que prefieren esquivar activamente.

#### Personaje 2: La Archimaga
| Stat | Valor |
|---|---|
| HP | 60 |
| Velocidad | Baja |
| Daño | Alto |
| Área | Grande |

- **Arma inicial:** Orbe de Tormenta — explosiones de área en posición aleatoria.
- **Pasiva única:** "Arcana" — cada 10 enemigos eliminados, el siguiente nivel ofrece 4 opciones en vez de 3.
- **Estilo:** Cañón de Cristal. Máximo daño, poca supervivencia.

#### Personaje 3: El Paladín Maldito
| Stat | Valor |
|---|---|
| HP | 150 |
| Velocidad | Baja |
| Daño | Bajo |
| Área | Normal |

- **Arma inicial:** Martillo Sagrado — ataques de melee en zona cercana.
- **Pasiva única:** "Fe de Acero" — cada 25 HP perdidos, aumenta el daño un 5% (acumulable hasta 5 veces).
- **Estilo:** Tanque. Para jugadores que prefieren builds resistentes.

---

## 10. Diseño de Enemigos

### Clasificación de Enemigos

| Tipo | Rol | Comportamiento |
|---|---|---|
| **Básico** | Carne de cañón | Moverse hacia el jugador y atacar cuerpo a cuerpo |
| **Rápido** | Flanqueador | Alta velocidad, bajo HP, aparece en grupos |
| **Tanque** | Obstáculo | Alta HP, lento, empuja al jugador |
| **A distancia** | Hostigador | Se mantiene alejado, lanza proyectiles |
| **Explosivo** | Kamikaze | Corre rápido hacia el jugador y explota al morir |
| **Elite** | Mini-boss ligero | Stats aumentados, habilidad especial, drop de oro garantizado |
| **Boss** | Jefe de oleada | HP elevado, múltiples fases, mecánicas únicas |

### Escalado de Enemigos

```
HP_escalado        = HP_base * (1 + 0.15 * minuto_actual)
Daño_escalado      = Daño_base * (1 + 0.10 * minuto_actual)
Velocidad_escalado = Velocidad_base + (0.01 * minuto_actual) [cap: 2x velocidad base]
```

### Enemigos Iniciales (v1.0)

1. **Esqueleto** — Básico. Anda hacia el jugador, golpe débil.
2. **Murciélago** — Rápido. Vuela, moviéndose en zig-zag.
3. **Gólem de Roca** — Tanque. Lento pero absorbe muchísimo daño.
4. **Brujo Espectral** — A distancia. Lanza bolas de energía.
5. **Bomba Andante** — Explosivo. Corre y explota al contacto.
6. **Caballero Oscuro** — Elite. Stats aumentados, aura de daño.
7. **Lich** — Boss. Invoca esqueletos, fases múltiples.

---

## 11. Diseño de Escenarios

### Bioma 1: La Cripta (Disponible en v1.0)
- **Ambiente:** Mazmorras subterráneas, piedra, antorchas.
- **Obstáculos:** Pilares, ataúdes, charcos de ácido.
- **Enemigos propios:** Esqueletos, Magos Muertos.
- **Música:** Dark ambient con percusión grave.
- **Jefe:** El Lich Ancestral.

### Bioma 2: Bosque Maldito (v1.1)
- **Ambiente:** Bosque nocturno, árboles retorcidos, luna llena.
- **Obstáculos:** Raíces, niebla densa (reduce visibilidad), zanjas.
- **Enemigos propios:** Lobos, Dríadas Corrompidas, Fantasmas.
- **Música:** Folk oscuro con instrumentos de cuerda.
- **Jefe:** La Dama del Bosque.

### Bioma 3: Ruinas Profanas (v1.2)
- **Ambiente:** Templo antiguo en ruinas, lava, runas brillantes.
- **Obstáculos:** Suelo con trampas de lava, columnas derrumbadas.
- **Enemigos propios:** Demonios, Cultistas, Gargoyles.
- **Música:** Épico/orquestal con corales.
- **Jefe:** El Archidemon.

### Estructura del Mapa
- Mapa generado proceduralmente dentro de límites predefinidos.
- Zona de juego: ~40×40 tiles isométricos visibles.
- El jugador no puede salir del mapa (bordes con obstáculos o niebla).
- Los enemigos aparecen en los bordes del área visible.

---

## 12. Sistema de Armas y Mejoras

### Armas (Lista Inicial)

| Arma | Tipo | Descripción |
|---|---|---|
| Daga Etérea | Proyectil | Proyectiles rápidos hacia el enemigo más cercano |
| Orbe de Tormenta | Área | Explosiones en posición aleatoria |
| Látigo de Fuego | Melee/Área | Golpea en arco alrededor del jugador |
| Espectros Giratorios | Orbital | Proyectiles que orbitan al jugador continuamente |
| Rayo Sagrado | Proyectil guiado | Rayo que sigue al enemigo de mayor HP |
| Martillo Sagrado | Melee | Golpe potente de corto alcance hacia adelante |
| Torbellino de Hielo | Área | Zona de frío continuo alrededor del jugador |
| Plaga de Cuervos | Proyectil múltiple | Lanza cuervos que buscan objetivos aleatoriamente |

### Ítems Pasivos (Lista Inicial)

| Ítem | Efecto |
|---|---|
| Amuleto de Poder | +20% daño de todas las armas |
| Botas de Viento | +25% velocidad de movimiento |
| Tomo Arcano | +1 arma adicional equipable |
| Armadura de Huesos | +30 HP máximo |
| Piedra de Área | +25% área de efecto de todas las armas |
| Reloj Roto | -15% cooldown de todas las armas |
| Vampirismo | Recupera 1 HP por cada 15 enemigos eliminados |
| Llamas Eternas | Ítem de evolución — activa la evolución del Látigo de Fuego |

### Tabla de Evoluciones

| Arma Base (Nv.5) | Ítem Requerido | Evolución | Descripción |
|---|---|---|---|
| Látigo de Fuego | Llamas Eternas | Látigo del Infierno | Daño x2, cadena de fuego, quemadura |
| Espectros Giratorios | Tomo Arcano | Corona Espectral | +4 órbitas, los espectros atraviesan enemigos |
| Rayo Sagrado | Amuleto de Poder | Juicio Divino | Rayo que afecta a los 3 enemigos de mayor HP |
| Torbellino de Hielo | Piedra de Área | Ventisca Eterna | Área x2, congela enemigos por 2 segundos |

---

## 13. Loop de Juego

### Sesión de Juego (Run Completa)

```
┌─────────────────────────────────────────────────────────────┐
│                     PANTALLA DE INICIO                      │
│              Selección de Personaje / Bioma                 │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                      INICIO DE RUN                          │
│         Personaje aparece en el mapa, oleada 1 comienza     │
└────────────────────────────┬────────────────────────────────┘
                             │
                    ┌────────┴────────┐
                    ▼                 ▼
            [Moverse y          [Enemigos atacan
            esquivar]            continuamente]
                    │                 │
                    └────────┬────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                   LOOP PRINCIPAL                            │
│  Matar enemigos → Recoger XP → Subir nivel → Elegir mejora  │
│              (repetir durante 10–30 minutos)                │
└────────────────────────────┬────────────────────────────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼                             ▼
       [Jugador muere]              [Tiempo límite]
              │                             │
              └──────────────┬──────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                   FIN DE RUN                                │
│    Pantalla de resultados: Estadísticas, moneda ganada      │
│    Desbloqueos permanentes aplicados                        │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                  MENÚ PRINCIPAL / META                      │
│        Gastar moneda en Tienda Permanente                   │
│        Iniciar nueva run                                    │
└─────────────────────────────────────────────────────────────┘
```

### Duración por Modo

| Modo | Tiempo | Descripción |
|---|---|---|
| Express | ~10 min | Para sesiones cortas; escalado rápido |
| Estándar | ~20 min | Dificultad equilibrada, recomendado |
| Maratón | ~30+ min | Escalado lento, mayor recompensa |

---

## 14. Interfaz de Usuario (UI/UX)

### HUD (Heads-Up Display) — Durante el Juego

```
┌─────────────────────────────────────────────────┐
│ [HP: ████████░░ 80/100]    [Tiempo: 12:34]      │
│                                                  │
│         ÁREA DE JUEGO ISOMÉTRICA                 │
│                                                  │
│ [XP: ████░░░░░░ Nivel 7]   [Armas: 🗡️🔮⚡]       │
└─────────────────────────────────────────────────┘
```

- **Barra de HP:** Esquina superior izquierda.
- **Temporizador de run:** Esquina superior central.
- **Barra de XP / Nivel actual:** Esquina inferior izquierda.
- **Íconos de armas activas:** Esquina inferior derecha.
- **Contador de kills (opcional):** Esquina superior derecha.

### Pantalla de Selección de Mejoras

- Se muestra al subir de nivel.
- 3 tarjetas con ícono, nombre, descripción y rareza.
- El juego se pausa o ralentiza mientras se elige.
- **Rarezas:** Común (gris), Raro (azul), Épico (morado), Legendario (dorado).

### Pantalla de Fin de Run

- Tiempo sobrevivido.
- Total de enemigos eliminados.
- Daño total infligido.
- Armas/pasivas usadas en el build final.
- Moneda permanente obtenida.
- Logros desbloqueados en esta run.

### Principios de UX

- **Claridad:** El jugador siempre sabe qué hace cada mejora.
- **Velocidad:** Las pantallas de selección son rápidas de leer (máx. 3 opciones).
- **Feedback inmediato:** Cada golpe, cada muerte, cada mejora tiene feedback visual y sonoro.
- **Sin frustración:** La dificultad viene del escalado progresivo, no de la falta de información.

---

## 15. Audio

### Música

| Momento | Estilo | Descripción |
|---|---|---|
| Menú principal | Dark ambient | Atmosférico, introductorio |
| Gameplay (inicio) | Dark folk/metal suave | Tensión creciente |
| Gameplay (mitad) | Metal orquestal | Intensidad media |
| Gameplay (final) | Metal épico | Caos controlado |
| Boss fight | Metal épico acelerado | Música de jefe |
| Pantalla de muerte | Triste/solemne | Breve, 10–15 segundos |
| Victoria/fin de run | Épico/triunfal | 10–15 segundos |

### Efectos de Sonido (SFX)

- Impacto de proyectiles (variaciones por tipo de arma).
- Muerte de enemigos (variaciones por tipo).
- Recogida de XP (sonido suave y satisfactorio).
- Subida de nivel (fanfarria breve).
- Recepción de daño por el jugador.
- Selección de mejora.
- Sonidos de UI (hover, clic, confirmación).

### Implementación de Audio
- **Motor de audio:** Unity Audio o FMOD (si se requiere mayor control).
- **Música adaptativa:** Transición suave entre intensidades según el tiempo de juego.

---

## 16. Monetización (Tentativo)

### Modelo Base
**Precio fijo** — Pago único en PC (Steam), sin microtransacciones de gameplay.

### Modelo Móvil (Freemium Ético)
- **Descarga gratuita** con contenido base completo (1 personaje, 1 bioma).
- **DLC / Expansión de contenido:** Personajes y biomas adicionales por pago único.
- **Sin pay-to-win:** Todas las ventajas de gameplay son desbloqueables jugando.
- **Publicidad:** Anuncio opcional para obtener una segunda oportunidad en el run (máx. 1 por sesión).

### Contenido Post-Launch
- Actualizaciones gratuitas con ajustes de balance.
- DLCs de pago con nuevos biomas, personajes y armas.

---

## 17. Roadmap de Desarrollo

### Fase 0 — Pre-producción *(Actual)*
- [x] Concepto y GDD inicial.
- [ ] Definición de scope para prototipo.
- [ ] Selección de assets placeholder.
- [ ] Setup del proyecto en Unity.

### Fase 1 — Prototipo Jugable
**Objetivo:** Demostrar el core loop funcionando.
- [ ] Personaje con movimiento isométrico (WASD).
- [ ] 1 arma automática funcional.
- [ ] Enemigos básicos con spawning y pathfinding.
- [ ] Sistema de HP (jugador y enemigos).
- [ ] Arte placeholder (formas geométricas o assets libres).
- [ ] **Hito:** El juego es jugable y divertido 5 minutos.

### Fase 2 — Sistemas Core
**Objetivo:** Implementar todos los sistemas principales.
- [ ] Sistema de oleadas escalable.
- [ ] Sistema de XP y subida de nivel.
- [ ] Pantalla de selección de mejoras (3 opciones).
- [ ] 4 armas distintas funcionales.
- [ ] 6 mejoras pasivas funcionales.
- [ ] Sistema de HP con feedback visual.
- [ ] **Hito:** Loop completo funcional (run de 10 minutos).

### Fase 3 — Contenido y Arte
**Objetivo:** Reemplazar placeholders con arte final.
- [ ] 3 personajes jugables con stats únicos.
- [ ] Sprites animados (mínimo 3 enemigos).
- [ ] Tilemap del Bioma 1 (Cripta).
- [ ] UI/HUD completo.
- [ ] Sistema de sonido básico (SFX + música).
- [ ] **Hito:** Vertical slice presentable.

### Fase 4 — Pulido y Build PC
**Objetivo:** Versión alpha jugable en PC.
- [ ] Balance de dificultad y escalado.
- [ ] Sistema de progresión meta.
- [ ] Pantalla de fin de run con estadísticas.
- [ ] Menú principal completo.
- [ ] Optimización de rendimiento en PC.
- [ ] **Hito:** Build PC alpha para playtesters.

### Fase 5 — Expansión y Móvil
**Objetivo:** Versión 1.0 multi-plataforma.
- [ ] Biomas 2 y 3.
- [ ] Roster completo de enemigos.
- [ ] Sistema de evoluciones de armas.
- [ ] Controles táctiles para Android/iOS.
- [ ] Optimización para móvil (60 FPS en gama media).
- [ ] **Hito:** Lanzamiento v1.0.

### Fase 6 — Post-Launch
- [ ] Corrección de bugs reportados.
- [ ] DLC de contenido (nuevos personajes/biomas).
- [ ] Modo desafío semanal.
- [ ] Tablas de clasificación (leaderboards).

---

## 18. Métricas de Éxito

### Métricas de Diseño (Playtest Internos)

| Métrica | Objetivo | Indicador |
|---|---|---|
| Retención de sesión | >80% termina la primera run | El core loop es satisfactorio |
| Tiempo promedio de run | 10–25 minutos | El escalado está balanceado |
| Repetición | >60% inicia una segunda run | La progresión meta engancha |
| Satisfacción de mejoras | >90% describe las elecciones como "interesantes" | El sistema de builds funciona |
| Curva de dificultad | <20% muere en los primeros 3 minutos | El juego no es injusto al inicio |

### Métricas de Negocio (Post-Launch)

| Métrica | Objetivo (6 meses) |
|---|---|
| Descargas PC (Steam) | 10,000+ |
| Calificación Steam | >85% positivas |
| Retención D7 (móvil) | >25% |
| Monetización móvil ARPU | Positivo (cubre hosting/soporte) |

---

## Apéndices

### Apéndice A — Glosario

| Término | Definición |
|---|---|
| **Bullet Heaven** | Género donde el jugador genera una cantidad abrumadora de proyectiles propios para eliminar hordas |
| **Run** | Una partida completa desde el inicio hasta la muerte o tiempo límite |
| **Build** | La combinación de armas y mejoras pasivas de un jugador en una run |
| **Sinergia** | Interacción positiva entre dos o más armas/mejoras que resulta en un efecto más poderoso que la suma individual |
| **Elite** | Enemigo con stats aumentados y habilidades especiales, más poderoso que los enemigos normales |
| **Evolución** | Transformación de un arma en su forma más poderosa al cumplir condiciones específicas |
| **Progresión meta** | Mejoras permanentes que persisten entre runs, acumuladas con el tiempo |
| **Spawn** | Acción de generar/aparecer enemigos en el mapa |
| **Pathfinding** | Sistema por el que los enemigos calculan su ruta hacia el jugador |

### Apéndice B — Referencias Técnicas Unity

- **Tilemap Isométrico:** `Unity Tilemap` con `IsometricZAsY` sorting.
- **Sprites animados:** `Animator Controller` con `AnimationClip` por estado.
- **Pooling de objetos:** `Object Pool` (Unity 2021+) para proyectiles y enemigos.
- **Pathfinding:** `NavMesh 2D` o paquete `A* Pathfinding Project`.
- **Build Targets:** `Build Settings > Android/iOS` con IL2CPP y ARM64.

### Apéndice C — Preguntas Abiertas

> Estos puntos requieren decisiones de diseño antes de iniciar la Fase 2:

1. ¿El mapa es infinito/procedimental o tiene límites fijos por bioma?
2. ¿Existe un modo historia con narrativa o es puramente arcade?
3. ¿Las runs tienen un jefe final obligatorio o el tiempo es el único límite?
4. ¿Los personajes tienen diálogos/voz o son silenciosos?
5. ¿El juego tiene multijugador cooperativo en el futuro (scope post-v1.0)?

---

*Documento sujeto a cambios durante el desarrollo. Última revisión: 2026-06-20.*
