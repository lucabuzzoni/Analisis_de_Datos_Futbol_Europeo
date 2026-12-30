
Autor: Luca Buzzoni

cohorte: 186376

Curso: Herramientas Basicas Para El Analisis De Datos
# Analisis de Datos Futbol Europeo 
En este proyecto se hará un analisis profundo sobre 6 ligas del futbol europeo entre la temporada 2014/15 y la temporada 2019/20. Este analisis se realiza en base a metricas avanzadas del deporte y a los registros detallados de los equipos en las temporadas con datos
## Objetivos de la investigacón
**Pregunta:1** Que relacion existe entre el índice de conversión y prevención (ICP) y la posición en la tabla del equipo? Y entre la diferencdia de goles esperados con la posición? cual de las dos es un mejor indicativo de la posicion del equipo

**Pregunta 2:** Que relacion existe entre ppda y pases profundos permitidos con la cantidad de goles esperados recibidos? Y entre los ppda rival y pases profundos dados con los goles esperados generados?

**Pregunta 3:** las conclusiones de la pregunta 1 cambian en funcion de la liga? Si es asi cuanto?

## Informacion del archivo
- **Nombre / fuente:** Kaggle
- **Link de descarga:** https://www.kaggle.com/datasets/slehkyi/extended-football-stats-for-european-leagues-xg?resource=download
- **Descripción:** El archivo posee variabilidad de datos y registros de los equipos de las 6 principales ligas europeas (Alemania,Francia,España,Inglaterra,Italia y Rusia) desde la temporada 2014/15 hasta la temporada 2019/2020

## Informacion del proyecto
**1:** La limpieza del archivo, el analisis exploratorio y parte del trabajo de visualizacion se realiza en codigo python. Dentro de cada celda del codigo se detalla en comentarios que hace el mismo, aparte habrá una celda de texto debajo de cada grafico y de algunas celdas de codigo con una breve conclusión del resultado. Adjunto el archivo dentro del proyecto
**2:** La otra parte de la visualización se realiza en Power BI mediante un dashboard adjuntado en el proyecto
**3:** Las conclusiones del proyecto se detallarán al final del archivo de codigo python en una celda de texto

## Explicación detallada sobre las métricas utilizadas en el análisis
Debido a que la métricas utilizadas son avanzadas y no muy conocidas, procedo a explicar que es y que mide cada métrica de esta indole.

**Goles Esperados (xG):** Mide la calidad de las ocaciones de gol creadas, donde cada ocación tiene un porcentaje de probabilidad de ser gol siempre menor al 100% (ninguna jugada por mas clara que sea te grantiza que va a ser gol); esta columna es la suma de todos los goles esperados de cada ocacion de cada equipo en cada temporada. Goles esperados en contra (xGa) es lo mismo pero en vez de con las ocaciones que uno crea con las ocaciones que le crean. Diferencia goles recibidos - xGA es la resta entre los xG y xGa. Durante el proyecto se puede referirá a Goles Esperados por sus siglas xG y a Goles esperados en contra como xGa

**PPDA:** Es una estadística que mide la intensidad de la presión defensiva de un equipo, donde contabiliza la cantidad de pases que el rival realiza hasta que el equipo realiza una accion defensiva en promedio; se toma el promedio de la temporada. La acción defensiva contabiiliza tanto recuperaciones de posesión y cortes de la jugada con falta como intentos donde no se logra cortar la jugada pero la acción se realiza igual. PPDA rival es lo mismo pero al reves, donde se contabilizon los pases que me permite hacer el rival antes de realizar una accion defensiva

**Pases Profundos:** son pases completados que llevan la pelota a una zona muy cercana al arco rival, generalmente dentro de los últimos 20 metros del campo aunque tambien se contabilizan algunos pases que rompen lineas defensivas. Esta métrica es la suma de todos los pases profundos dados a lo largo de la temporada Pases Profundos Rival contabiliza los pases profundos que el equipo en cuestión.

**Índice De Conversión Y Prevención":** Se calcula como la multiplicacion entre la división de los goles hechos y los goles esperados con la division entre los goles esperados recibidos y los goles recibidos. La idea de este índice es medir como rinden en las áreas los equipos, de formas tal que si un equipo mete mas goles de los esperados aumenta el indice (se lee que tienen muy buenos delanteros ya que son muy eficientes para hacer goles) y si reciben menos goles de los esperados pasa lo mismo (se lee que tienen un gran arquero o muy buenos defensas ya que evitan recibir goles de ocasiones muy buenas).

**Índice De Proactividad De Juego:** Mide el nivel de protagonismo de un equipo, basado en la cantidad de pases profundos que dan y reciben y ppda y pdda rival. Mientras mas alto esten en comparación a sus rivales de liga durante la temporada en pases profundos hechos y en ppda rival mas alto será el índice, mientras mas cercano a cero esté el equipo en ppda y en pases profundos permitidos mas alto será el índice.  
 Este tiene un componente ofensivo y uno defensivo:
##### Componente Ofensivo (Comp_Of):
Consolida la verticalidad de la posesión y la permisividad de presión que el rival ejerce sobre nuestro equipo:

<p align="center">
  <strong>Comp_Of = [ ( Pases Profundos / Máx_L,T(Pases Profundos) ) + ( PPDA Rival / Máx_L,T(PPDA Rival) ) ] / 2</strong>
</p>

##### Componente Defensivo (Comp_Def):
Establece la pasividad defensiva según el volumen de pases permitidos antes de recuperar la pelota (PPDA) y los pases al área permitidos:

<p align="center">
  <strong>Comp_Def = [ ( PPDA / Máx_L,T(PPDA) ) + ( Pases Profundos Permitidos / Máx_L,T(Pases Profundos Permitidos) ) ] / 2</strong>
</p>

##### Consolidación Final (IPJ):
Dado que un valor alto de pasividad defensiva (Comp_Def) representa un estilo reactivo, se sustrae de 1 para transformarlo en proactividad y se promedia formalmente con el espectro ofensivo:

<p align="center">
  <strong>IPJ = [ ( Comp_Of + (1 - Comp_Def) ) / 2 ] × 100</strong>
</p>

Este índice lo creé para agrupar los datos de ppda y los de pases profundos para compararlos con la diferencia de goles esperados y hacer un analisis bivariado entre ambas variables y asi responder la pregunta 2 en un gráfico.

Autor: Luca Buzzoni
