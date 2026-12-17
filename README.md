<p align="center">
  <img src="docs/readme/compras-banner.jpg" alt="Compras Inteligentes: comparador de precios entre HEB, Aurrerá y Walmart" width="100%">
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="Datos JSON locales" src="https://img.shields.io/badge/Datos-JSON%20locales-305a4b">
</p>

# Compras Inteligentes

**Compras Inteligentes** es una aplicación web hecha con Streamlit para comparar precios de productos básicos entre **HEB**, **Aurrerá** y **Walmart**. A partir de una selección de productos y de la ubicación del usuario, la app muestra la opción más barata por tienda, la sucursal más cercana y una ruta estimada en el mapa.

## Capturas

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/readme/comparacion-walmart.png" alt="Comparación de precios en la pestaña Walmart" width="100%">
      <br><sub>Comparación de precios — pestaña Walmart</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/readme/comparacion-aurrera.png" alt="Comparación de precios en la pestaña Aurrerá" width="100%">
      <br><sub>Comparación de precios — pestaña Aurrerá</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="docs/readme/ruta.png" alt="Recomendación de tienda y ruta activa" width="72%">
      <br><sub>Recomendación de tienda y ruta activa</sub>
    </td>
  </tr>
</table>

> Capturas de la aplicación ejecutándose en local con una ubicación de prueba en Monterrey.

### Comparación de precios

Al seleccionar productos, la app consulta los JSON locales y muestra la opción más barata de cada tienda para cada producto seleccionado. La barra lateral concentra las categorías, la ubicación activa y las cadenas disponibles.

### Tienda recomendada y ruta

Con la ubicación activa, aparece la sucursal más cercana y su distancia estimada. Al finalizar la compra, la ruta queda activa en la barra lateral y en la tarjeta de resumen.

## ¿Qué hace?

- Ofrece un catálogo de **5 categorías** con 5 productos cada una: higiene personal, limpieza del hogar, alimentos básicos, frutas y verduras, y abarrotes.
- Compara el **producto más barato por subcategoría** entre HEB, Aurrerá y Walmart.
- Muestra los resultados en pestañas por tienda, con imagen, nombre, precio y enlace cuando está disponible.
- Obtiene la ubicación del usuario mediante geolocalización del navegador o, si no está disponible, mediante una ubicación aproximada por IP.
- Calcula la **tienda más cercana** entre 10 sucursales de ejemplo en Monterrey (HEB, Aurrerá, Walmart, Soriana y Chedraui) usando la fórmula de Haversine.
- Estima el tiempo de traslado en minutos y muestra un **mapa interactivo con Folium** y una línea de ruta hacia la tienda recomendada.
- Permite finalizar la compra para conservar la tienda destino y la ruta activa en la sesión.

## Estructura del proyecto

```text
ComprasYSuministros/
├── interfaz.py                  # Aplicación Streamlit: UI, geolocalización, tiendas y mapa
├── utils/
│   ├── getProductsFromJSON.py   # Carga y filtra productos por categoría y subcategoría
│   └── getBestOptions.py        # Encuentra el producto con menor precio por subcategoría
├── scrapping/
│   ├── heb.py                   # Scraper de HEB (Selenium + Edge)
│   ├── aurrera.py               # Scraper de Aurrerá (undetected-chromedriver)
│   └── walmart.py               # Scraper de Walmart (undetected-chromedriver)
├── data/
│   ├── heb_productos.json       # Productos procesados de HEB
│   ├── aurrera_productos.json   # Productos procesados de Aurrerá
│   └── walmart_productos.json   # Productos procesados de Walmart
└── docs/readme/                 # Banner e imágenes usadas en este README
```

## Requisitos

- **Python 3.10 o superior**.
- Conexión a internet para geolocalización, mapas, imágenes de productos y scraping.
- Para ejecutar la interfaz no necesitas navegadores adicionales.
- Para actualizar los datos con los scrapers:
  - **Google Chrome** para `scrapping/walmart.py` y `scrapping/aurrera.py`.
  - **Microsoft Edge** para `scrapping/heb.py`.

## Instalación

1. Clona el repositorio y entra al proyecto:

```bash
git clone https://github.com/deltahbc2/ComprasYSuministros.git
cd ComprasYSuministros
```

2. Crea y activa un entorno virtual:

```bash
python -m venv .venv

# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

3. Instala las dependencias:

```bash
pip install streamlit folium streamlit-folium requests streamlit-geolocation pandas selenium undetected-chromedriver webdriver-manager
```

## Cómo ejecutar la app

```bash
streamlit run interfaz.py
```

Streamlit abrirá la aplicación en el navegador (por defecto en `http://localhost:8501`). Desde ahí puedes:

1. Elegir una categoría en la barra lateral.
2. Marcar los productos que buscas.
3. Comparar precios en las pestañas de HEB, Aurrerá y Walmart.
4. Activar la ubicación precisa desde la barra lateral.
5. Revisar la tienda recomendada, la distancia y el tiempo estimado.
6. Pulsar **Finalizar compra y ver ruta** para activar la ruta en el mapa.

## Cómo se calculan los resultados

1. `utils/getProductsFromJSON.py` carga el JSON de cada tienda y filtra los bloques que coinciden con la categoría y subcategorías seleccionadas.
2. `utils/getBestOptions.py` convierte los precios a número y conserva el producto con el precio mínimo de cada subcategoría.
3. `interfaz.py` reparte los resultados en las pestañas de HEB, Aurrerá y Walmart.
4. Si hay ubicación, `encontrar_tienda_mas_cercana()` calcula la distancia y el tiempo estimado.
5. `mostrar_mapa_con_ruta()` genera el mapa de Folium con marcadores, círculos de distancia y la ruta hacia la tienda destino.

## Actualizar los datos

Los archivos de `data/` se generan con los scrapers. Para refrescar el catálogo, ejecuta cada script por separado:

```bash
python scrapping/heb.py
python scrapping/aurrera.py
python scrapping/walmart.py
```

Cada scraper recorre las categorías y subcategorías definidas en el propio script y sobrescribe su archivo correspondiente en `data/`.

> Los scrapers dependen del HTML actual de cada tienda y de que los navegadores locales estén disponibles. Si una tienda cambia su sitio, añade captchas o cambia la versión de Chrome, puede ser necesario ajustar el scraper.

## Notas y limitaciones

- La geolocalización precisa requiere permiso del navegador y un contexto seguro (`localhost` o HTTPS). Si falla, la app intenta usar la ubicación aproximada por IP y, como último recurso, una ubicación por defecto en Monterrey.
- Las sucursales y sus coordenadas están definidas directamente en `interfaz.py`. La distancia es en línea recta (Haversine) y el tiempo es una estimación a 30 km/h; no es una ruta real por calles ni incluye tráfico.
- El mapa usa mosaicos de CartoDB Positron. Si el proveedor muestra avisos de API key, conviene cambiar la fuente de tiles en `mostrar_mapa_con_ruta()`.
- Algunas URLs de imagen de HEB pueden caducar (por ejemplo, devolver error 400); al volver a ejecutar el scraper se actualizan. La app intenta mostrar una imagen de respaldo si la carga falla.
- Los datos provienen de búsquedas por subcategoría, por lo que el producto más barato puede no coincidir exactamente con la presentación esperada. Revisa siempre nombre y contenido antes de comprar.
- Los scrapers de Walmart y Aurrerá usan `undetected-chromedriver` y una ruta/versión de Chrome definida en el código; ajústala a tu entorno si es necesario.

## Stack

`Python` · `Streamlit` · `Folium` · `streamlit-folium` · `streamlit-geolocation` · `pandas` · `requests` · `Selenium` · `undetected-chromedriver` · `webdriver-manager`

## Repositorio

- GitHub: [deltahbc2/ComprasYSuministros](https://github.com/deltahbc2/ComprasYSuministros)
