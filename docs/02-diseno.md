# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso. Borra los bloques «Guía» al rellenar.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Tiempo real | WebSocket es una API del navegador para comunicación bidireccional entre cliente y servidor, sin sondeo | https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API | 2026-12-03 | `leído` |
| Tiempo real | Socket.IO es una librería de comunicación bidireccional por eventos; usa WebSocket si puede y añade reconexión, buffering y broadcasting | https://socket.io/docs/v4/ | 2026-12-03 | `leído` |
| Base de datos vectorial | Chroma es infraestructura de datos para IA de código abierto (Apache 2.0): guarda embeddings con metadatos y permite búsqueda densa, dispersa e híbrida | https://docs.trychroma.com/ | 2026-12-03 | `leído` |
| Base de datos vectorial | Una BD vectorial almacena e indexa vectores de alta dimensión y busca por similitud con baja latencia; se usa en RAG | https://www.ibm.com/think/topics/vector-database | 2026-12-03 | `leído` |
| API del LLM | La Gemini API tiene un nivel gratuito con límites y modelos concretos; el nivel de pago añade más modelos y límites | https://ai.google.dev/gemini-api/docs/pricing | 2026-12-03 | `leído` |
| API del LLM | La API de OpenAI se cobra por tokens; recibe prompts y devuelve texto, y el límite de contexto acota prompt + respuesta | https://platform.openai.com/docs/introduction | 2026-12-03 | `leído` |
| API del LLM | La API de Claude se cobra por uso; es REST, con autenticación por cabeceras, SDKs oficiales y una Messages API para conversaciones | https://platform.claude.com/docs/en/api/overview | 2026-12-03 | `leído` |
| API del LLM | Ollama ejecuta modelos abiertos en local sin coste por uso en tu hardware y expone una API compatible con OpenAI y Anthropic; también ofrece modelos en la nube de pago | https://docs.ollama.com/ | 2026-12-03 | `leído` |
| Frontend | React es una librería para construir interfaces con componentes, JSX, estado y props | https://react.dev/learn | 2026-12-03 | `leído` |
| Frontend | MDN explica que React no es un framework, que se integra con ReactDOM y que se suele montar con Vite | https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Frameworks_libraries/React_getting_started | 2026-12-03 | `leído` |
| Despliegue | Docker empaqueta una aplicación con sus dependencias en una imagen y la ejecuta en contenedores | https://docs.docker.com/get-started/ | 2026-12-03 | `leído` |
| Despliegue | Docker usa el kernel de Linux para aislar procesos; aporta modularidad, capas, rollback y despliegue rápido | https://www.redhat.com/en/topics/containers/what-is-docker | 2026-12-03 | `leído` |

## 2. Viabilidad técnica (CE 2b)

| Criterio | Alternativa A: Gemini API (nube) | Alternativa B: Ollama (local) |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | No la he usado todavía; es una API REST con documentación y ejemplos oficiales | Sí, ya la he usado |
| Coste | Nivel gratuito con límites; el nivel de pago se cobra por token | Sin coste por uso en mi equipo; el software es gratuito y ya tengo GPU dedicada |
| ¿Cubre mis requisitos? | Sí, en teoría: puede generar la narración del máster (RF-06), pero falta probarlo con una partida real | Sí: ya funciona en mi equipo; falta comprobar si el modelo local mantiene una partida de 30 minutos |
| Principal riesgo | Límites del nivel gratuito, cambios de precio o de modelos y dependencia de un servicio externo | Que el modelo local no dé la calidad suficiente o no quepa en la GPU; más configuración y mantenimiento |

**Decisión y motivo:** Elijo **Gemini API** como opción principal para el máster IA porque no exige mantener modelos en local, tiene nivel gratuito y deja el equipo libre para el resto de la aplicación. **Ollama** queda como alternativa local ya probada, útil si falla la conexión o si el coste sube. La decisión se revisará cuando pruebe Gemini con una partida real.

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| Frontend web | Interfaz React: fichas, tablero, tiradas y chat | RF-01, RF-02, RF-03, RNF-02 |
| Backend y API | Node.js + Express: usuarios, fichas y campañas | RF-01, RF-04, RNF-03, REST-03 |
| Tiempo real | Socket.IO: salas, tiradas y movimientos compartidos | RF-02, RF-03, RF-05, RNF-01 |
| Memoria de campaña | Chroma y registro de eventos de la partida | RF-04, RF-06, RNF-03 |
| Máster IA | Integración con Gemini y alternativa Ollama; prompts y contexto | RF-06, REST-02 |
| Despliegue | Docker y configuración del entorno sin claves | REST-01, REST-02 |

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 Crear y editar una ficha de personaje en menos de 3 pasos | Prueba manual: contar los pasos y comprobar que la ficha se guarda y se recupera |
| OBJ-02 Tiradas y movimientos visibles en todos los clientes en menos de 1 s | Prueba con 3 clientes y timestamps en cliente; diferencia menor de 1 s |
| OBJ-03 Recuperar la memoria de la campaña al reabrir la partida | Prueba sí/no: cerrar la partida, reabrirla y comprobar que siguen los eventos |
| OBJ-04 Conducir una partida de 30 minutos en solitario con el máster IA | Prueba sí/no: sesión de 30 min con el máster IA y registro de la partida |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| Fichas de personaje, tiradas, tablero compartido y memoria de campaña | Tienda de contenido o compraventa: no es el objetivo del proyecto |
| Tiempo real para varios jugadores | Aplicación móvil nativa: el alcance es una web de escritorio |
| Máster IA en modo un jugador | Automatización de reglas de todos los sistemas: demasiado alcance |
| Despliegue con Docker | Máster IA multijugador: se deja para una versión posterior |
| Datos de ejemplo sin datos personales reales | Datos personales reales: prohibido por REST-03 |

## 5. Recursos (CE 2e)

| Recurso | Tipo (personal / material) | Cantidad | Para qué parte |
|---|---|---|---|
| Desarrollador (alumno) | Personal | 1 | Todas las partes |
| PC con GPU dedicada | Material | 1 | Máster IA (Ollama) y desarrollo general |
| Conexión a internet | Material | 1 | Documentación, repositorio y Máster IA (Gemini) |
| Node.js + npm | Material | 1 instalación | Backend y API / Tiempo real |
| Docker | Material | 1 instalación | Despliegue |
| Navegador web | Material | 2 | Frontend web y Tiempo real (pruebas) |
| Git | Material | 1 instalación | Todas las partes (control de versiones) |
| Gemini API (nivel gratuito) | Material | 1 cuenta/proyecto | Máster IA |
| Ollama + modelo local | Material | 1 instalación | Máster IA (alternativa local) |

## 6. Presupuesto (CE 2f)

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---:|---:|---:|---|
| Desarrollador (alumno) | 1 | 0 € | 0 € | No aplica (trabajo propio) |
| PC con GPU dedicada (ya disponible) | 1 | 0 € | 0 € | No aplica (recurso propio) |
| Conexión a internet (ya disponible) | 1 | 0 € | 0 € | No aplica (recurso propio) |
| Node.js + npm | 1 instalación | 0 € | 0 € | https://nodejs.org/en/download (2026-12-17, `leído`) |
| Docker | 1 instalación | 0 € | 0 € | https://www.docker.com/pricing/ (2026-12-17, `leído`) |
| Navegador web | 2 | 0 € | 0 € | https://www.mozilla.org/es-ES/firefox/new/ (2026-12-17, `leído`) |
| Git | 1 instalación | 0 € | 0 € | https://git-scm.com/downloads (2026-12-17, `leído`) |
| Gemini API (nivel gratuito) | 1 cuenta | 0 € | 0 € | https://ai.google.dev/gemini-api/docs/pricing (2026-12-03, `leído`) |
| Ollama + modelo local | 1 instalación | 0 € | 0 € | https://ollama.com/ (2026-12-03, `leído`) |
| **Total** |  |  | **0 €** |  |

## 7. Financiación (CE 2g)

**Dinero necesario para empezar:** 0 €

| Origen del dinero | Cantidad | Condiciones |
|---|---:|---|
| Recursos propios (PC e internet) | 0 € | Ya disponibles |
| Software y servicios gratuitos (Node.js, Docker, Git, navegador, Gemini nivel gratuito, Ollama) | 0 € | Uso según términos y licencias de cada servicio |

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    J1["Jugador 1"] -->|"fichas, tiradas y movimientos"| APP["Mesa Virtual de Rol (web)"]
    J2["Jugador 2"] -->|"fichas, tiradas y movimientos"| APP
    M["Máster humano"] -->|"dirige la partida"| APP
    APP -->|"sincroniza la partida"| J1
    APP -->|"sincroniza la partida"| J2
    APP -->|"guarda y recupera la memoria"| DB["Chroma (BD vectorial)"]
    APP -->|"genera la narración (principal)"| GEM["Gemini API"]
    APP -.->|"alternativa local"| OLL["Ollama"]
```

**Cómo leerlo:** Los jugadores y el máster usan la aplicación desde el navegador y reciben los cambios en tiempo real. La aplicación guarda la memoria de la partida en Chroma y pide la narración a Gemini; Ollama es la alternativa local.

### 8.2 Partes de la aplicación, datos e interfaz

#### 8.2.1 Partes de la aplicación

```mermaid
flowchart LR
    U["Jugador / Máster"] --> W["Frontend web: React"]
    W --> S["Backend: Node.js + Express + Socket.IO"]
    S --> B[("Chroma: memoria de campaña")]
    S --> IA["Máster IA: Gemini API (Ollama alternativa)"]
```

**Cómo leerlo:** El jugador o el máster usa el frontend React. El backend gestiona la API y el tiempo real, guarda la memoria en Chroma y consulta al máster IA (Gemini como principal y Ollama como alternativa).

#### 8.2.2 Datos

```mermaid
erDiagram
    USUARIO ||--o{ CAMPANA : "participa"
    CAMPANA ||--o{ PERSONAJE : "tiene"
    CAMPANA ||--o{ EVENTO : "registra"
    PERSONAJE ||--o{ EVENTO : "genera"
    USUARIO {
        int id
        string nombre
        string rol
    }
    CAMPANA {
        int id
        string nombre
        string estado
    }
    PERSONAJE {
        int id
        int campana_id
        string nombre
        string atributos
        string notas
    }
    EVENTO {
        int id
        int campana_id
        string tipo
        string contenido
        date fecha
    }
```

**Cómo leerlo:** Un usuario participa en campañas. Cada campaña tiene personajes y registra eventos (tiradas, mensajes o acciones); un personaje también puede generar eventos.

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| Inicio/Sala | Jugador / Máster | Lista o crea campañas y entra en una sala | RF-04, RF-05 |
| Partida | Jugador / Máster | Tablero compartido, chat, tiradas y estado de la partida en tiempo real | RF-02, RF-03, RF-05, RF-06 |
| Ficha | Jugador | Ver y editar los datos del personaje | RF-01 |

```mermaid
flowchart LR
    P1["Inicio/Sala"] -->|"entrar o crear campaña"| P2["Partida"]
    P2 -->|"abrir ficha"| P3["Ficha"]
    P3 -->|"guardar y volver"| P2
```

**Cómo leerlo:** Se entra por Inicio/Sala, desde ahí se pasa a la Partida y, cuando hace falta, se abre la Ficha y se vuelve a la Partida.

## 9. Calidad a controlar (CE 2i)

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Accesibilidad / usabilidad | Las 3 pantallas principales se pueden usar en navegador de escritorio | Prueba manual en Inicio/Sala, Partida y Ficha (RNF-02) |
| Rendimiento | < 1 s entre una acción y su vista en otro cliente, con 3 clientes | Prueba con 3 clientes y timestamps en cliente (RNF-01 / OBJ-02) |
| Seguridad | 0 claves en git | Revisión del repositorio y de la configuración; solo variables de entorno (REST-01) |
| Privacidad | 0 datos personales reales en pruebas o demos | Revisión de los datos usados; solo datos de ejemplo (REST-03) |
| Fiabilidad de memoria | La partida reabierta conserva los eventos registrados | Prueba sí/no: cerrar y reabrir una partida y comprobar los eventos (OBJ-03) |
