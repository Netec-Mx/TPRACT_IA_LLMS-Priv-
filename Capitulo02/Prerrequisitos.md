# Prerrequisitos del taller

Este archivo es para quien prepara el equipo: instructor o soporte. Los participantes del taller no instalan programas, librerías ni bases de datos. Ellos siguen solo [README.md](README.md).

Este taller continúa el capítulo 1 en el mismo Windows Server. Visual Studio Code, Python y Qdrant ya deben estar listos, y Qdrant debe seguir encendido. La colección `financial_products_basic` del capítulo 1 se conserva.

La terminal de los participantes es PowerShell.

## Qué debe quedar listo

| Pieza | Para qué sirve |
|---|---|
| Lo preparado en el capítulo 1 | Visual Studio Code, Python 3.11.9, Qdrant y la clave de OpenAI |
| Elasticsearch 8 en Windows | Busca por palabras exactas (BM25), en español |
| Clave de Cohere | Vuelve a ordenar los fragmentos según la pregunta |
| Librerías nuevas de Python | Elasticsearch, Cohere y la evaluación RAGAS |
| Carpeta `C:\TallerRAG\Capitulo02` | Carpeta de trabajo de este taller |
| Archivo `.env` dentro de esa carpeta | Claves de OpenAI y Cohere, y direcciones de Qdrant y Elasticsearch |

La carpeta de trabajo se llama `Capitulo02`. El nombre lleva el cero: `Capitulo02`. La sección 3 explica cómo crearla y cómo dejar dentro cada archivo.

## 1. Librerías nuevas

> **Importante: usa una conexión por cable.** En este paso se descargan RAGAS, Cohere, Elasticsearch y las librerías que necesitan, más de 100 MB. En el paso 2 se descarga Elasticsearch, unos 500 MB. Por wifi (inalámbrica) la descarga puede tardar mucho o cortarse. Conecta el equipo a la red con cable de red (Ethernet) antes de empezar. Si solo hay wifi, acércate al módem y no cierres la ventana de PowerShell mientras descarga.

En una ventana de PowerShell distinta de la de Qdrant, ejecuta este comando. Instala las librerías con las versiones probadas con Python 3.11.9. La opción `--disable-pip-version-check` evita los avisos de actualización de pip; no cambia lo que se instala.

```powershell
python -m pip install elasticsearch==8.19.3 cohere==7.4.0 ragas==0.4.4 datasets==5.2.0 --disable-pip-version-check
```

`elasticsearch` va fijo en la serie 8 a propósito. Sin versión, pip instala hoy la serie 9, y esa versión no se puede conectar a Elasticsearch 8.19, que es el que se instala en el paso 2.

> **Aviso sobre lo que verás en pantalla:**
>
> - Al final aparece una línea larga que empieza con `Successfully installed`. Además de las librerías de la lista, menciona otros paquetes que ellas necesitan, cada uno con su propio número de versión. Es normal. Lo importante es que en esa lista aparezcan las librerías del comando con las versiones indicadas.
> - **No actualices pip ni las librerías.** Si en algún momento ves un mensaje que sugiere una versión más reciente, ignóralo. El taller se probó con las versiones que instalan estos comandos; usa esas.

| Librería | Uso en el taller |
|---|---|
| `elasticsearch` | Guarda y busca los fragmentos por palabras |
| `cohere` | Reordena los fragmentos con la pregunta |
| `ragas` y `datasets` | Calculan fidelidad, relevancia y precisión del contexto |

Python 3.11.9, LangChain, Qdrant y OpenAI quedan como los instaló el capítulo 1. Si este servidor no tiene el capítulo 1, prepara primero [Prerrequisitos.md](../Capitulo01/Prerrequisitos.md) y deja Qdrant encendido.

## 2. Elasticsearch en Windows Server

Elasticsearch es la búsqueda por palabras. Se instala aparte de Qdrant. Las dos quedan encendidas al mismo tiempo.

### 2.1 Descargar y colocar el programa

1. Descarga el zip de Windows de Elasticsearch 8.19:

https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.19.23-windows-x86_64.zip

2. Descomprime el zip.
3. Renombra la carpeta descomprimida a `C:\Elasticsearch`. Dentro debe existir `C:\Elasticsearch\bin\elasticsearch.bat`.

### 2.2 Dejarlo sin contraseña, antes del primer arranque

Abre `C:\Elasticsearch\config\elasticsearch.yml` con Visual Studio Code. Al final del archivo agrega estas dos líneas:

```yaml
discovery.type: single-node
xpack.security.enabled: false
```

Guarda el archivo. Hazlo antes de iniciar Elasticsearch por primera vez. Así el taller se conecta a `http://localhost:9200` sin usuario ni contraseña.

### 2.3 Iniciar Elasticsearch

Abre PowerShell y ejecuta:

```powershell
$env:ES_JAVA_OPTS = "-Xms512m -Xmx512m"
Set-Location C:\Elasticsearch\bin
.\elasticsearch.bat
```

Deja esa ventana abierta durante todo el taller. En el navegador del servidor abre `http://localhost:9200`. Debes ver un texto con `"tagline" : "You Know, for Search"`.

Qdrant sigue en su propia ventana. No la cierres.

### 2.4 Si pide contraseña o no arranca

Eso pasa cuando Elasticsearch ya arrancó una vez con la seguridad automática.

1. Cierra la ventana de Elasticsearch.
2. Borra la carpeta `C:\Elasticsearch\data`.
3. Confirma que `elasticsearch.yml` tiene las dos líneas del paso 2.2.
4. Vuelve a ejecutar `elasticsearch.bat`.

## 3. Crear la carpeta Capitulo02 y sus archivos

La carpeta de trabajo es:

`C:\TallerRAG\Capitulo02`

Ahí viven la guía y los programas. Los documentos de productos los crea el participante al ejecutar `crear_documentos.py`. No los copies a mano.

Estos archivos aparecen durante la sesión. No los crees ahora:

- `datos\documentos\`
- `configuracion.json`
- `resultados_evaluacion.json`
- `RESUMEN.md`

Si Qdrant o Elasticsearch ya están corriendo, abre otra ventana de PowerShell para estos comandos.

### 3.1 Crear la carpeta

#### Qué haces

Creas la carpeta de trabajo de este taller. `New-Item` la crea. `-Force` permite ejecutarlo de nuevo si la carpeta ya existe.

#### Resultado esperado

En el Explorador de archivos existe `C:\TallerRAG\Capitulo02`.

#### Código a ejecutar

```powershell
New-Item -ItemType Directory -Force -Path "C:\TallerRAG\Capitulo02"
```

### 3.2 Copiar los archivos del material

Los archivos salen de la carpeta `Capitulo02` del material del curso: la misma carpeta donde está este `Prerrequisitos.md`.

#### Qué haces

Copias esa carpeta a `C:\TallerRAG\Capitulo02`. Entran la guía, este archivo y los programas `.py`. Sustituye `PEGA_AQUI_LA_RUTA` por la ruta real del material. En Visual Studio Code: clic derecho en la carpeta `Capitulo02` del material, **Copiar ruta**.

Si el material ya está en `C:\TallerRAG\Capitulo02`, no lo copies sobre sí mismo. Pasa al paso 3.3.

#### Resultado esperado

```text
C:\TallerRAG\Capitulo02
├── README.md
├── Prerrequisitos.md
├── herramientas.py
├── revisar_entorno.py
├── crear_documentos.py
├── comparar_cortes.py
├── guardar_busqueda.py
├── guardar_palabras.py
├── buscar_hibrido.py
├── responder.py
└── evaluar.py
```

#### Código a ejecutar

```powershell
$origen = "PEGA_AQUI_LA_RUTA\Capitulo02"
$destino = "C:\TallerRAG\Capitulo02"
Copy-Item -Path (Join-Path $origen "*") -Destination $destino -Recurse -Force
Remove-Item -LiteralPath (Join-Path $destino "__pycache__") -Recurse -Force -ErrorAction SilentlyContinue
```

### 3.3 Comprobar que están todos los archivos

#### Qué haces

El comando revisa los 11 archivos del taller. Escribe `OK` cuando el archivo está y `FALTA` cuando no está.

#### Resultado esperado

Once líneas `OK` y ninguna línea `FALTA`.

#### Código a ejecutar

```powershell
$base = "C:\TallerRAG\Capitulo02"
$archivos = @(
  "README.md",
  "Prerrequisitos.md",
  "herramientas.py",
  "revisar_entorno.py",
  "crear_documentos.py",
  "comparar_cortes.py",
  "guardar_busqueda.py",
  "guardar_palabras.py",
  "buscar_hibrido.py",
  "responder.py",
  "evaluar.py"
)
foreach ($relativo in $archivos) {
  $ruta = Join-Path $base $relativo
  if (Test-Path -LiteralPath $ruta) {
    Write-Output "OK     $relativo"
  } else {
    Write-Output "FALTA  $relativo"
  }
}
```

## 4. Claves y archivo .env

Hace falta una clave de OpenAI con saldo y una clave de Cohere. La clave de Cohere se crea en https://dashboard.cohere.com/api-keys. El plan gratuito alcanza para este taller.

El archivo `.env` se crea en `C:\TallerRAG\Capitulo02`.

### Qué haces

El comando crea `.env` con las dos claves, Qdrant, Elasticsearch y los modelos. Después abres el archivo y sustituyes las dos claves de ejemplo por las claves reales.

Cada clave va en una sola línea, sin comillas y sin espacios alrededor del signo `=`.

`COHERE_RERANK_MODEL` se queda en `rerank-multilingual-v3.0` porque los documentos están en español. `OPENAI_EMBEDDING_MODEL` se queda en `text-embedding-3-small`.

No subas `.env` a un repositorio.

### Resultado esperado

Existe `C:\TallerRAG\Capitulo02\.env` con las claves reales.

### Código a ejecutar

```powershell
@"
OPENAI_API_KEY=sk-coloca-aqui-la-clave-real
COHERE_API_KEY=coloca-aqui-la-clave-cohere
QDRANT_HOST=localhost
QDRANT_PORT=6333
ELASTICSEARCH_HOST=localhost
ELASTICSEARCH_PORT=9200
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
OPENAI_CHAT_MODEL=gpt-4o
COHERE_RERANK_MODEL=rerank-multilingual-v3.0
"@ | Set-Content -LiteralPath "C:\TallerRAG\Capitulo02\.env" -Encoding utf8
```

Para poner las claves reales:

1. En Visual Studio Code, menú **Archivo** > **Abrir carpeta**.
2. Elige `C:\TallerRAG\Capitulo02`.
3. Abre `.env` y sustituye las dos claves de ejemplo.
4. Guarda con `Ctrl+S`.

## 5. Checklist final

Usa esta lista para confirmar que el equipo quedó bien preparado. Sigue los puntos en orden y marca cada casilla cuando hayas hecho lo que indica y veas el resultado esperado. Si un resultado no coincide, vuelve al paso señalado entre paréntesis. Las casillas se marcan con un clic en la página del taller; las marcas se guardan solo en tu navegador y siguen ahí si vuelves a abrir la página.

### Python y librerías

Abre una ventana de PowerShell distinta de las de Qdrant y Elasticsearch, y ejecuta cada comando por separado.

- [ ] Ejecuta `python --version`. Debe mostrar exactamente `Python 3.11.9` ([capítulo 1](../Capitulo01/Prerrequisitos.md), paso 2).
- [ ] Ejecuta este comando. Debe mostrar `elasticsearch 8.19.3`, `cohere 7.4.0`, `ragas 0.4.4` y `datasets 5.2.0` (paso 1). Si `elasticsearch` muestra una versión 9, vuelve a ejecutar el comando del paso 1:

  ```powershell
  python -c "from importlib.metadata import version as v; [print(p, v(p)) for p in ['elasticsearch','cohere','ragas','datasets']]"
  ```

### Qdrant y Elasticsearch

- [ ] La ventana de Qdrant del capítulo 1 sigue abierta. Ejecuta `(Invoke-RestMethod http://localhost:6333).version`. Debe mostrar `1.16.2` ([capítulo 1](../Capitulo01/Prerrequisitos.md), paso 4).
- [ ] La ventana de `elasticsearch.bat` sigue abierta. En el navegador del servidor, `http://localhost:9200` muestra un texto con `"number" : "8.19.23"` y `"tagline" : "You Know, for Search"`, sin pedir usuario ni contraseña (pasos 2.2 y 2.3).

### Carpeta del taller y claves

- [ ] Ejecuta otra vez el comando del paso 3.3. Debe mostrar once líneas `OK` y ninguna `FALTA` (paso 3).
- [ ] Ejecuta `Test-Path C:\TallerRAG\Capitulo02\.env`. Debe mostrar `True`. Al abrir el archivo en Visual Studio Code, `OPENAI_API_KEY` y `COHERE_API_KEY` tienen las claves reales, no las de ejemplo (paso 4).

### Prueba en Visual Studio Code

- [ ] Abre Visual Studio Code, selecciona **Archivo > Abrir carpeta** y elige `C:\TallerRAG\Capitulo02`. Abre **Terminal > Nueva terminal**. La terminal debe ser PowerShell y la ruta debe terminar en `Capitulo02`. Si la ruta no termina así, ejecuta `Set-Location C:\TallerRAG\Capitulo02`.
- [ ] En esa terminal, ejecuta `python .\revisar_entorno.py`. Debe terminar con `Todo listo. Puedes continuar.` (pasos 1 a 4). La salida completa es esta:

  ```text
  Embeddings listos. Cada lista tiene 1536 números.
  Modelo de respuestas listo. Dijo: LISTO
  Qdrant listo en localhost:6333.
  Colección del primer taller lista. Fragmentos: ...
  Búsqueda por palabras lista. Elasticsearch 8.19.23, estado green o yellow.
  Reordenamiento listo con Cohere.
  Todo listo. Puedes continuar.
  ```

  El número de fragmentos depende del capítulo 1. El estado de Elasticsearch puede decir `green` o `yellow`. La frase **Todo listo** debe aparecer.

Cuando todas las casillas estén marcadas, el equipo está listo para el taller. Deja Qdrant y Elasticsearch encendidos.

## 6. Durante la sesión

- Qdrant permanece encendido.
- Elasticsearch permanece encendido.
- Los participantes abren `C:\TallerRAG\Capitulo02` en Visual Studio Code.
- Los participantes no instalan software ni ejecutan `pip`.
- La colección nueva se llama `financial_products_optimized`. La del capítulo 1, `financial_products_basic`, se conserva.

## 7. Limpieza, solo al cerrar todos los talleres

Cierra la ventana de `elasticsearch.bat`. Qdrant puede seguir si todavía se usa el capítulo 1.

Para apagar Qdrant, cierra su ventana o, si lo iniciaste con Docker en el capítulo 1, usa las instrucciones de limpieza de ese capítulo.
