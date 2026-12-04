# ConnectaTel: Análisis de uso de servicios móviles

Análisis exploratorio de datos sobre el uso de llamadas y mensajes de los clientes de **ConnectaTel**, una empresa de telecomunicaciones con operaciones en México y Colombia.

---

## Objetivo del proyecto

Entender cómo usan realmente los clientes los servicios móviles para:

- Identificar **patrones de uso** de llamadas y mensajes.
- Detectar **comportamientos atípicos** (posible fraude, errores de registro o uso muy intenso).
- Descubrir qué **segmentos de clientes** tienen necesidades distintas.
- Apoyar decisiones para **mejorar la oferta de planes** y la experiencia del usuario.

### Preguntas del negocio

1. ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
2. ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?
3. ¿Cómo varía el uso según la edad y el tipo de plan contratado?
4. ¿Qué patrones ayudan a diseñar mejores planes y a mejorar la satisfacción del cliente?

---

## Datasets utilizados

| Archivo | Descripción |
|---|---|
| `plans.csv` | Catálogo de planes: precio, minutos incluidos, GB incluidos y costo por extra. |
| `users_latam.csv` | Información de los clientes: edad, ciudad, fecha de registro, plan contratado y fecha de baja (churn). |
| `usage.csv` | Detalle del uso real: tipo de registro (llamada o mensaje), fecha, duración de las llamadas y longitud de los mensajes. |

> Los archivos deben estar en la misma carpeta que el notebook (o ajustar las rutas en la celda de carga).

---

## Etapas del análisis

1. **Cargar y explorar:** carga de los tres datasets y revisión de su estructura y tipos de datos.
2. **Identificación de problemas de calidad:** conteo de nulos, detección de valores centinela (como `-999` en `age` y `"?"` en `city`) y revisión de fechas fuera de rango.
3. **Limpieza básica:**
   - `age`: el valor `-999` se reemplazó por la mediana.
   - `city`: el valor `"?"` se reemplazó por `"Unknown"`.
   - `reg_date`: las fechas futuras (año 2026) se marcaron como nulas.
   - `duration` y `length`: los nulos se dejaron tal cual, ya que dependen del tipo de registro (MAR): la duración solo existe en llamadas y la longitud solo en mensajes.
4. **Estadísticas descriptivas:** media, mediana y percentiles de las variables numéricas y categóricas.
5. **Visualización y outliers:** histogramas por plan y boxplots, con detección de outliers por el método IQR. Se decidió conservarlos, porque representan a los usuarios de uso intenso.
6. **Segmentación:** clasificación de clientes por edad (Joven, Adulto, Adulto Mayor) y por nivel de uso (Bajo, Medio, Alto), con gráficos de conteo.
7. **Insight ejecutivo:** conclusiones y recomendaciones comerciales.
8. **Publicación:** notebook y README en GitHub.

---

## Herramientas

- Python 3
- Jupyter Notebook
- `pandas`, `numpy`, `matplotlib`, `seaborn`

---

## Cómo ejecutar el notebook

### Opción 1: Google Colab

1. Sube el notebook (`.ipynb`) a Google Colab, o ábrelo desde GitHub con **Archivo > Abrir cuaderno > GitHub**.
2. Sube los tres archivos CSV al entorno de Colab (panel de archivos de la izquierda) o móntalos desde Google Drive.
3. Ejecuta todas las celdas con **Entorno de ejecución > Ejecutar todo**.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TU_USUARIO/TU_REPOSITORIO/blob/main/NOMBRE_DEL_NOTEBOOK.ipynb)

### Opción 2: Jupyter local

1. Clona el repositorio:
   ```bash
   git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
   cd TU_REPOSITORIO
   ```
2. (Opcional) Crea un entorno virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate      # En Windows: venv\Scripts\activate
   ```
3. Instala las dependencias:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
4. Abre el notebook:
   ```bash
   jupyter notebook
   ```

---

## Guía rápida de reproducción

1. Verifica que `plans.csv`, `users_latam.csv` y `usage.csv` estén en la carpeta del proyecto.
2. Abre el notebook y ejecuta las celdas **en orden**, de arriba hacia abajo.
3. Revisa que los resultados coincidan con los principales hallazgos:
   - `users` tiene 4.000 filas y `usage` tiene 40.000 registros.
   - Hay 40 fechas de registro imposibles (año 2026).
   - Solo `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada` presentan outliers (únicamente por arriba).
4. Las gráficas y el insight ejecutivo se generan al final del notebook.

---

## Principales hallazgos

- No existe un cliente "típico" único: hay segmentos con necesidades distintas según edad y nivel de uso.
- La mayoría de los clientes tiene uso medio; un grupo pequeño de alto uso consume mucho más y tiende a tener plan Premium.
- Los outliers no parecen errores de captura, sino clientes de uso intenso (posiblemente negocios).
- Oportunidades: plan de alto consumo, migración de Básico a Premium (sobre todo en clientes de 28 a 36 años), plan ligero para bajo uso y plan enfocado en adultos mayores.

---

## Estructura del repositorio

```
├── README.md
├── NOMBRE_DEL_NOTEBOOK.ipynb
├── plans.csv
├── users_latam.csv
└── usage.csv
```

---

## Autor

Fernando Moreno Palacio: [LinkedIn](https://www.linkedin.com/in/fernando-moreno-palacio-438556248/) | [GitHub](https://github.com/D-Fernando-A)
