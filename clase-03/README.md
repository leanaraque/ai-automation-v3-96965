# Clase 3 · Cada mensaje, su camino

Hoy los mensajes de la clínica, cada uno con la categoría que le puso el prompt de la Clase 1, siguen su camino solos en n8n: una urgencia le llega a Matías y el resto recibe su respuesta.

**Herramienta:** n8n Cloud, en [app.n8n.cloud/login](https://app.n8n.cloud/login). Si todavía no tenés cuenta: [guía para abrirla](../antes-de-la-clase-3.md) (5 minutos, gratis, 14 días).

## Lo que vimos

- **JSON:** pares `clave: valor` entre llaves. Cada mensaje es un JSON.
- **Item:** cada JSON adentro de n8n. Seis mensajes son seis items, y **cada nodo trabaja una vez por cada item**.
- **Tipos de nodo:** el **trigger** arranca el flujo; las **acciones** hacen algo en otro servicio; las **transformaciones** cambian los datos o eligen el camino.
- **Expresión:** un campo que usa el dato que llega, entre dobles llaves: `{{ $json.paciente }}`. Se arrastra el campo desde el panel **INPUT**.
- **IF:** dos caminos (true y false). **Switch:** tres o más, con una salida extra para lo que no coincide. **Aggregate:** junta varios items en uno.

## JSON en dos minutos

```json
{
  "paciente": "Jorge Acosta",
  "mensaje": "Me duele muchísimo una muela desde anoche, no puedo dormir",
  "categoria": "urgencia"
}
```

- La **clave** es la etiqueta, siempre entre comillas: `"paciente"`, `"mensaje"`, `"categoria"`.
- El **valor** es el dato: `"Jorge Acosta"`. El texto va entre comillas; los números, no (`"edad": 34`).

| Expresión | Con el item de arriba devuelve |
|---|---|
| `{{ $json.paciente }}` | `Jorge Acosta` |
| `{{ $json.categoria }}` | `urgencia` |
| `Urgencia de {{ $json.paciente }}` | `Urgencia de Jorge Acosta` |
| `{{ $json.Categoria }}` (con mayúscula) | nada: la clave `Categoria` no existe |

## Los flujos para copiar y pegar en n8n

Un flujo de n8n es un archivo JSON. Para traerlo a tu n8n:

1. Abrí el archivo en GitHub (links de la tabla).
2. Copialo entero con el botón de copiar: los dos cuadraditos, arriba a la derecha del archivo.
3. En n8n: botón **+** (arriba a la izquierda) > **New workflow**, hacé clic en un lugar vacío del lienzo y pegá con **Ctrl+V** (en Mac, **Cmd+V**).

| Flujo | Qué tiene | Archivo |
|---|---|---|
| PASO 1 terminado | Mensaje de prueba, IF "¿Es urgencia?" y los dos caminos | [paso-1/un-mensaje-dos-caminos.json](https://github.com/leanaraque/ai-automation-v3-96965/blob/main/clase-03/paso-1/un-mensaje-dos-caminos.json) |
| PASO 2, punto de partida | Los seis mensajes del día, un item por mensaje | [inicio/mensajes-del-dia.json](https://github.com/leanaraque/ai-automation-v3-96965/blob/main/clase-03/inicio/mensajes-del-dia.json) |
| PASO 2 terminado | Switch por categoría, respuesta de obra social, Aggregate de urgencias y aviso para Matías | [final/mensajes-del-dia.json](https://github.com/leanaraque/ai-automation-v3-96965/blob/main/clase-03/final/mensajes-del-dia.json) |

## PASO 1, paso a paso (para rehacerlo en casa)

1. **+** > **New workflow**. Cambiá el nombre (**My workflow**) por `Clase 3 · PASO 1`.
2. **Add first step…** > **Trigger manually**.
3. **+** a la derecha del trigger > **Edit Fields (Set)**. Título: `Mensaje de prueba`. **Add Field** tres veces, tipo **String**:
   - `paciente` = `Jorge Acosta`
   - `mensaje` = `Me duele muchísimo una muela desde anoche, no puedo dormir`
   - `categoria` = `urgencia`
4. **+** > **If**. Título: `¿Es urgencia?`. Arrastrá `categoria` desde **INPUT** al primer cuadro, dejá **is equal to** y escribí `urgencia` en el de la derecha.
5. En la salida **true**: **+** > **Edit Fields (Set)**, título `Avisar a Matías`, campo `aviso` en modo **Expression**: `Urgencia de {{ $json.paciente }}: {{ $json.mensaje }}`
6. En la salida **false**: **+** > **Edit Fields (Set)**, título `Respuesta automática`, campo `respuesta` en modo **Expression**: `Hola {{ $json.paciente }}, gracias por escribir. Matías te responde en breve.`
7. **Execute workflow** (abajo en el centro). Tiene que salir por **true** con el aviso para Matías.

**Rompelo a propósito:** cambiá `categoria` por `precio` (sale por false). Después, en el IF, escribí `{{ $json.Categoria }}` con mayúscula: no da error, pero la urgencia sale por false. Por eso las claves se arrastran.

## Qué salió en las pruebas (n8n 2.50.12)

| Prueba | Resultado |
|---|---|
| PASO 1 con `urgencia` | true: `Urgencia de Jorge Acosta: Me duele muchísimo una muela desde anoche, no puedo dormir` |
| PASO 1 con `precio` | false: `Hola Jorge Acosta, gracias por escribir. Matías te responde en breve.` |
| PASO 1 con `{{ $json.Categoria }}` | false, sin error: la urgencia se pierde |
| Switch con los seis mensajes | turno 1, precio 1, obra_social 1, urgencia 2, otro 1 |
| Respuesta de obra social | `Hola Carla Núñez, sí: atendemos por Salud Plus y MediSur.` |
| Aggregate + aviso | `Matías: hoy hay 2 urgencias para atender.` |

## Guardá tus flujos

La prueba de n8n Cloud dura 14 días y, al vencer, **n8n borra todo**. En cada workflow: menú de los tres puntos junto al nombre > **Export JSON**. Se baja un archivo `.json`; guardalo en una carpeta del curso. Para abrirlo otra vez: workflow nuevo > menú de los tres puntos > **Import** > **From file**.

## Tarea

1. Rehacé el PASO 1 con tu propio proceso: un **Edit Fields** con un dato de prueba, un **IF** con tu pregunta y dos caminos.
2. Escribí el mapa de tu flujo como lista: trigger, nodos y salida, con qué entra y qué sale de cada uno. Es la parte 3 de la Preentrega 2.

## Tu Preentrega 2

La consigna completa está en la plataforma. Pide un flujo que reciba o consulte datos de afuera (un Webhook o una API por HTTP, el tema de la Clase 4), que los procese con al menos dos nodos de lógica o transformación donde aporten, un mapa del flujo, una salida clara y una reflexión sobre qué pasa si la API falla. Con lo de hoy ya podés hacer la lógica y el mapa.

**Ejemplo con la clínica (mapa del flujo):**

| Nodo | Qué entra | Qué sale |
|---|---|---|
| Trigger (Webhook, Clase 4) | El WhatsApp que llega | 1 item: paciente, mensaje, categoría |
| Switch "Separar por categoría" | 1 item | El mismo item, por la salida de su categoría |
| Edit Fields "Responder obra social" | El item de obra_social | `respuesta` con el nombre del paciente |
| Aggregate "Juntar urgencias" | Los items de urgencia | 1 item con la lista de mensajes |
| Edit Fields "Aviso para Matías" | Ese item | `aviso` con la cantidad de urgencias |

## Glosario

| Término | En una línea |
|---|---|
| **JSON** | Formato de texto con pares clave: valor entre llaves |
| **Item** | Cada JSON que viaja por n8n; los nodos trabajan uno por uno |
| **Trigger** | El nodo que arranca el flujo |
| **Expresión** | Un campo que usa datos del item que llega: `{{ $json.clave }}` |
| **`$json`** | El JSON del item que entra al nodo |
| **INPUT / OUTPUT** | Lo que entra y lo que sale de un nodo, en su panel |
| **Fallback (Extra Output)** | La salida del Switch para lo que no coincide con ninguna regla |
| **Split Out** | Convierte una lista en un item por elemento |
| **Aggregate** | Junta varios items en uno con una lista |
