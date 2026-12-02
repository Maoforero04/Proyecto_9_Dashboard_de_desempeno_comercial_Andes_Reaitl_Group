## Dashboard interactivo de ingresos 2024 vs 2025

Dashboard interactivo en Power BI para analizar la evolución de los ingresos de Andes Retail Group en Colombia, Perú y Chile, y ubicar dónde y por qué cambiaron entre 2024 y 2025.

### 🎯 Objetivo del proyecto
- **Vista Overview:** responder "¿Cómo ha evolucionado el ingreso total entre 2024 y 2025?" con una lectura ejecutiva rápida.
- **Vista Detalle:** responder "¿Por qué cambiaron los ingresos?" explorando estación, categoría, región, nivel de venta y país.
- Comunicar los hallazgos con una narrativa SCQA (Situación, Complicación, Pregunta, Respuesta) y un mensaje ejecutivo para Slack.

### 📊 Dataset utilizado
**`Andes_Retail_Group_2024_2025.xlsx`**
- 5.000 pedidos entre enero de 2024 y diciembre de 2025.
- 12 columnas: `ID_Pedido`, `Fecha_Pedido`, `Estación`, `ID_Cliente`, `Segmento_Cliente`, `Región`, `País`, `Categoría_Producto`, `Unidades_Vendidas`, `Precio_Unitario`, `Ingresos` y `Costo`.
- Cobertura: Colombia, Perú y Chile.

### 🔍 Etapas del análisis
1. **Conexión y exploración:** importación del Excel en Power BI y revisión de tipos de datos, columnas y métricas clave.
2. **Preparación de datos:** ajuste de tipos de datos, configuración regional de `Fecha_Pedido` a español (Latinoamérica), creación de la columna condicional `Nivel_Venta` (Venta Alta si `Ingresos` ≥ 1000, Venta Baja en caso contrario) y validación de calidad con el perfil de columnas.
3. **Diseño y planificación:** definición de las preguntas de cada vista, KPIs, gráficos, jerarquía visual y filtros.
4. **Visualizaciones:**
   - *Overview:* tarjetas KPI (Ingresos, Costo, Unidades vendidas y Pedidos), gráfico de líneas mensual, y barras por país y por segmento de cliente.
   - *Detalle:* gráficos por estación, categoría, región y nivel de venta, más una tabla de detalle por país.
5. **Filtros e interacciones:** segmentadores de Año, País, Categoría, Segmento y Nivel de venta, con interacciones entre visuales configuradas en **Edit interactions**.
6. **Narrativa:** historia del dashboard con el modelo SCQA y mensaje ejecutivo tipo Slack.
7. **Publicación:** archivo `.pbix` y PDF compartidos en Google Drive.

### ▶️ Cómo abrir el dashboard
Este proyecto es un archivo de Power BI y no un notebook, así que no se ejecuta en Google Colab.
1. Instala [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito, solo para Windows).
2. Descarga el archivo `.pbix` de este repositorio.
3. Ábrelo con Power BI Desktop.

También puedes ver el dashboard sin instalar nada en el PDF incluido en la carpeta de Google Drive: 
[Ver carpeta en Google Drive](https://drive.google.com/drive/folders/1-bS7f_o5IE07lHTL07Mhjw34o3xaSZn_?usp=sharing)

### 🔁 Guía de reproducción
1. Abre Power BI Desktop y ve a **Home → Get data → Excel workbook**, y selecciona `Andes_Retail_Group_2024_2025.xlsx`.
2. Haz clic en **Transform data** y verifica los tipos de datos.
3. Configura `Fecha_Pedido` con **Change type → Using locale** (Español).
4. Agrega la columna condicional `Nivel_Venta` con **Add column → Conditional column**.
5. Activa el perfil de columnas en **View** y valida la calidad de los datos.
6. Haz clic en **Close & apply** y construye las dos páginas (**Overview** y **Detalle**) con los visuales descritos en las etapas.
7. Configura los segmentadores y las interacciones con **Edit interactions**.

### ⚠️ **Nota:** 
Si abres el `.pbix` desde otra carpeta o computador y los datos no cargan, actualiza la ruta del Excel en **Home → Transform data → Data source settings**.
