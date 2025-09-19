Proyecto EDA y Dashboard – Airbnb Madrid

Descripción del Proyecto
El objetivo de este proyecto fue analizar el mercado de alojamientos en Madrid mediante datos de Airbnb y construir un dashboard interactivo en Power BI que permita explorar patrones de precios, distribución de propiedades, desempeño de hosts y disponibilidad de alojamiento.

Se combinaron dos herramientas:
Python (Pandas) para limpieza, transformación y preparación de datos.
Power BI para visualización, segmentación y análisis dinámico.

columnas relevantes:
"id", "latitude", "longitude", "price", "room_type", "property_type","availability_365", "host_is_superhost", "number_of_reviews",
"estimated_revenue_l365d", "neighbourhood_cleansed"

KPIs Indicadores Clave
Se diseñaron 5 KPIs principales que se muestran en la parte superior del dashboard:
Total Precio: Suma total de los precios listados.
Precio Promedio: Promedio de precios por noche.
Ingresos Promedio: Promedio de ingresos estimados en el último año.
Porcentaje Host Premium: Porcentaje de hosts con estado de Superhost (Sí/No).
Número de Reseñas: Total de reseñas registradas.

Visualizaciones:

Distribución de Propiedades por Tipo de Habitación
gráfico de barras agrupada
permite ver qué tipo de alojamiento es más común (entire home/apt, private room, shared room).

Precio Promedio por Tipo de Propiedad
gráfico de columnas 100 % apiladas
muestra qué tipo de propiedad tiene mayor o menor precio promedio (apartamentos, casas, estudios).

Mapa de Calor de Ubicación
mapa
identifica zonas de Madrid con precios más altos o más bajos.

Disponibilidad del Año
gráfico de columnas apiladas
mide cuántas propiedades están disponibles pocos días o todo el año.

Precio Promedio según Disponibilidad
gráfico combinado (columnas apiladas + línea)
detecta si las propiedades disponibles más días tienen precios más altos.


Filtros:
Se implementaron segmentaciones para análisis interactivo:

Barrio y Distrito: Filtra por zonas de Madrid.

Tipo de Habitación: Permite ver solo un tipo de alojamiento.

Disponibilidad: AnualFiltra por rango de días disponibles.

Host Premium: Filtra alojamientos de superhosts.



Observaciones y Hallazgos Detallados

Concentración Geográfica:
La mayoría de los alojamientos se concentran en el centro de Madrid (Gran Vía, Centro, Chamberí y Salamanca). Esto es coherente con el interés turístico de la zona.

Distribución de Tipos de Habitación:

Los alojamientos de tipo Entire home/apt representan el mayor porcentaje.

Las Private rooms son la segunda opción más común, ideales para viajeros de bajo presupuesto.

Las Shared rooms tienen mínima representación (<2%).

Precios Promedio por Tipo de Propiedad:

Propiedades como Lofts y Apartamentos tienen un precio promedio más alto.

Estancias como Habitaciones compartidas tienen precios considerablemente más bajos.

Disponibilidad Anual:

Gran parte de los alojamientos están disponibles más de 200 días al año.

Los menos disponibles suelen corresponder a alojamientos ocasionales.

Ingresos Estimados:

Los alojamientos con mayor disponibilidad tienden a generar mayores ingresos anuales.

Sin embargo, los precios no siempre son proporcionales a los días disponibles (efecto de propiedades premium en zonas turísticas).

Superhosts:

El porcentaje de hosts premium (superhosts) es relativamente alto, lo que indica que Madrid tiene un mercado profesionalizado en Airbnb.

Los superhosts concentran mayor número de reseñas y mejores calificaciones de los huéspedes.




Conclusión

El dashboard desarrollado ofrece una visión clara y dinámica del mercado de Airbnb en Madrid.
Permite analizar precios, tipos de propiedad, distribución geográfica, disponibilidad y desempeño de los hosts, con KPIs y filtros interactivos.

Esto lo convierte en una herramienta útil para:

Identificar oportunidades de inversión.

Comparar el comportamiento de distintas zonas.

Entender la relación entre disponibilidad, precio y reseñas.







