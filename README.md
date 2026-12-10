# Clima público: estaciones meteorológicas de Argentina

#### Video Demo: https://www.youtube.com/watch?v=ytmy6KUjyJ0

#### Description:

Clima público es un mapa en vivo con unas 1600 estaciones meteorológicas de Argentina. Junta 17 fuentes públicas, entre redes oficiales (SMN, INTA, INA, SNIH y redes provinciales) y redes privadas o ciudadanas que publican sus datos abiertamente (WeatherLink, Ambient Weather, Weathercloud, AWEKAS, CWOP y Sensor.Community). Las pasa a un formato común y las muestra en un solo mapa, coloreadas por temperatura o por la lluvia del día. El mapa publicado se actualiza solo cada 5 minutos:

**https://franconeirotti.github.io/Clima-publico/**

### El problema

En Argentina hay muchas estaciones meteorológicas, pero sus datos están repartidos. Cada organismo, provincia o plataforma publica por su lado, en su propio formato (JSON, texto plano, partes SYNOP, METAR) y con sus propias unidades. Para comparar el tiempo en dos lugares había que abrir varios sitios y convertir unidades a mano. Este proyecto resuelve eso con una sola vista común.

### Cómo funciona

El proyecto tiene tres piezas:

1. **Backend en Python** (`servidor.py` y la carpeta `fuentes/`). Descarga cada fuente, limpia los valores, descarta duplicados y valores atípicos, y arma un único JSON. Usa solo la biblioteca estándar de Python, sin dependencias externas.
2. **Frontend de un solo archivo** (`static/index.html`). HTML, CSS y JavaScript con Leaflet y OpenStreetMap. Dibuja los marcadores, la lista de estaciones, el detalle de cada una y la hoja deslizable del celular.
3. **Automatización con GitHub Actions**. Un workflow corre el backend cada 5 minutos y publica el JSON; otro publica la página en GitHub Pages. Así el sitio funciona sin un servidor propio.

El mismo código corre de dos formas. En modo local, `python servidor.py` levanta un servidor HTTP que actualiza las fuentes en segundo plano y responde en `/api/estaciones`. En el sitio publicado, GitHub Actions corre `python servidor.py --generar` y la página lee un archivo estático.

### Qué hace cada archivo

**`servidor.py`**. Es el centro del backend. Tiene la lista `FUENTES`, cuyo orden define la prioridad de cada red. Un programador revisa cada 15 segundos qué fuentes están vencidas y descarga cada una en su propio hilo. Si una fuente falla, conserva sus últimos datos buenos y reintenta a los 3 minutos. La función `_combinar()` junta todo: descarta lecturas de más de 12 horas, quita valores atípicos, elimina duplicados y pasa la lluvia de una estación duplicada a la que se muestra. Sirve el resultado comprimido con gzip y con `ETag`, para que el navegador no vuelva a bajar datos que no cambiaron. Con `--generar` hace una sola pasada y escribe `estaciones.json`.

**`fuentes/comun.py`**. Las utilidades que comparten todas las fuentes. Define `CAMPOS`, la lista de campos del formato común, y `estacion()`, que arma cada estación y falla si un campo está mal escrito. `limpiar()` anula valores fuera de rango físico (por ejemplo, temperaturas imposibles o presión 0) y completa la humedad o el punto de rocío cuando falta uno de los dos. `valores_atipicos()` compara cada estación con sus vecinas a menos de 100 km. También tiene funciones para descargar, convertir unidades, guardar en caché y filtrar las estaciones que quedan dentro de Argentina.

**Un módulo por fuente en `fuentes/`**. Todos tienen la misma forma: un `ID`, un `NOMBRE`, opcionalmente `MINUTOS` (cada cuánto se actualiza) y una función `obtener()` que devuelve una lista de estaciones.

- `metar.py`: aeropuertos argentinos, desde la API pública de aviationweather.gov.
- `smn.py`: archivo de tiempo presente del Servicio Meteorológico Nacional. No trae coordenadas, así que las cruza por nombre con el listado de estaciones del SMN.
- `smn_coordenadas_manual.json`: coordenadas cargadas a mano para las estaciones del SMN que no coinciden por nombre.
- `synop.py`: partes SYNOP de las estaciones del SMN, vía OGIMET. Sirven de respaldo y aportan la lluvia, que el archivo de tiempo presente no trae.
- `mendoza.py`: red agrometeorológica de Contingencias Climáticas de Mendoza.
- `sanluis.py`: Red de Estaciones Meteorológicas de San Luis.
- `eeaoc.py`: red de la Estación Experimental Obispo Colombres, en Tucumán.
- `bcp.py`: red de la Bolsa de Cereales y Productos de Bahía Blanca.
- `hidraulica_er.py`: estaciones automáticas de la Dirección de Hidráulica de Entre Ríos.
- `inta.py`: estaciones automáticas del INTA que transmiten en tiempo real.
- `snih.py`: Sistema Nacional de Información Hídrica.
- `ina.py`: base del sistema de alerta del Instituto Nacional del Agua.
- `weatherlink.py`: estaciones Davis que sus dueños dejan públicas en WeatherLink.
- `ambient.py`: mapa público de Ambient Weather.
- `awekas.py`: red de estaciones particulares AWEKAS.
- `cwop.py`: estaciones ciudadanas de la red CWOP, vía findU.com.
- `weathercloud.py`: mapa público de Weathercloud.
- `sensor_community.py`: sensores ciudadanos de temperatura y humedad de Sensor.Community.

**`static/index.html`**. Toda la interfaz en un solo archivo. Dibuja cada estación como un marcador con su valor y un color según la escala. La forma del marcador indica el tipo de fuente: las redes privadas llevan borde punteado porque sus datos no están verificados. Con poco zoom divide la pantalla en una grilla y muestra una estación por celda, la de mejor prioridad, para que el mapa siga siendo legible. Incluye una lista sincronizada con el mapa, búsqueda, "cerca mío", el modo lluvia, el detalle de cada estación con un enlace propio y, en el celular, un panel que se desliza desde abajo.

**`.github/workflows/datos.yml`**. El bucle de datos. GitHub Actions no garantiza un cron exacto cada 5 minutos, así que cada corrida queda en un bucle de unas 5 h 30 min que genera los datos cada 5 minutos y, al terminar, lanza la corrida siguiente. Antes de empezar verifica que no haya otra corrida activa, para no tener dos bucles a la vez. Publica `estaciones.json` y la carpeta `cache/` en la rama `datos`, siempre con un único commit, así el repositorio no crece. Un cron cada 30 minutos sirve de respaldo por si la cadena se corta.

**`.github/workflows/pages.yml`**. Publica `static/index.html` en GitHub Pages cada vez que cambia `main`. Antes de publicar, cambia la dirección de los datos en la página: de `/api/estaciones` (modo local) al archivo `estaciones.json` de la rama `datos`.

### Decisiones de diseño

- **Un formato común con una interfaz mínima.** Cada fuente solo tiene que implementar `obtener()`. Sumar una red nueva es crear un archivo y agregarlo a `FUENTES`, sin tocar el resto del código.
- **Duplicados a menos de 2 km, con prioridad.** La misma estación puede llegar por dos fuentes, como el SMN y sus partes SYNOP. Se muestra la de la fuente que aparece primero en `FUENTES`, y las oficiales van antes que las privadas. Para buscar vecinas rápido, las estaciones se agrupan en una grilla de unos 5 km.
- **Un hilo por fuente.** Algunas fuentes tardan minutos porque consultan estación por estación. Con un hilo por fuente, las lentas no demoran a las rápidas y el mapa se va completando.
- **Caché en disco.** El último resultado de cada fuente se guarda en `cache/`. Al reiniciar, el mapa aparece completo al instante y solo se piden las fuentes vencidas.
- **Sin dependencias externas.** Usar solo la biblioteca estándar hace que el proyecto corra con cualquier Python 3.10 o superior, sin instalar nada.
- **Cada período de lluvia en su propio campo.** Cada red informa la lluvia de un período distinto: del día, de la última hora, de 24 horas o del día pluviométrico que termina a las 9. En lugar de forzar todo a un solo número, cada período se guarda en su campo (`precip_hoy_mm`, `precip_24h_mm`, etc.) y el detalle los muestra por separado.
- **Sin servidor propio.** GitHub Actions y GitHub Pages permiten publicar el mapa gratis. El costo es que GitHub pausa los workflows programados de un repositorio sin actividad durante 60 días.

### Límites conocidos

- Las redes privadas no están verificadas: una estación puede estar al sol o mal calibrada. El filtro de atípicos ataja lo grosero, no lo sutil.
- Weathercloud no informa la hora de cada lectura, así que se usa la de la descarga.
- Entre el ciclo de 5 minutos, la caché de GitHub y la recarga del navegador, un dato puede tardar entre 10 y 15 minutos en verse.
- El sitio muestra solo el último dato de cada estación; no guarda historia.

### Cómo correrlo

Requisitos: Python 3.10 o superior.

```
python servidor.py                  # abre http://127.0.0.1:8000
python servidor.py --red-local      # para verlo desde el celular en la misma red
python servidor.py --generar salida # una sola pasada: escribe salida/estaciones.json
```

### Uso de herramientas de IA

Siguiendo la política de CS50 para el proyecto final, cito las herramientas de IA que usé:

- **GitHub Copilot.** Lo usé para planificar el proyecto y como asistente al escribir el código. Por eso 9 de los 11 commits del repositorio figuran como coescritos con Copilot (`Co-authored-by: Copilot`). También generé con Copilot una guía de estudio del proyecto, que usé para repasar cómo funciona cada parte. Las decisiones sobre qué fuentes incluir, cómo combinarlas y cómo mostrar los datos fueron mías, y revisé y probé el código antes de publicarlo.
- **Claude.** Me ayudó a redactar el borrador de este README a partir del código y de esa guía, y a armar las diapositivas y el guion del video de presentación. Revisé y ajusté esos textos.
