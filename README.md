# Estudio de caso: Bellabeat Leaf (Hábitos, constancia de registro y ritmos de uso)

Análisis exploratorio en Python y tablero interactivo en Tableau Public sobre constancia de registro, distribución de actividad y ritmos semanales/horarios.

![Dashboard Bellabeat](Dashboard_bellabeat.png)

## Hallazgos principales
- Mayor constancia de registro se asocia con más pasos diarios (`9.002` en uso constante vs `6354` en uso moderado y `5.117` en uso bajo, este último con `n=1` sin registro de sueño).
- Mayor actividad el día sábado (`8.947` pasos), con concentración entre las `12:00` y las `19:00`).

## Limitaciones
Conjunto de datos correspondiente al año 2016, con una muestra pequeña (`n=33` en actividad y `n=24` en sueño) y correlación sin causalidad; por lo tanto, se requieren datos demográficos, contexto de uso y de sueño más completos.

## Recursos y enlaces
- [Dashboard interactivo en Tableau Public](https://public.tableau.com/app/profile/pia.castro.galaz/viz/ProyectoBellabeat_17976347327760/Dashboard)
- [Documento del proyecto (01_Caso_Bellabeat_Plan)](https://docs.google.com/document/d/1ckJRkp5TCV0hxthsvtEa3U9ObPb6Dq3eWv3s8FX5hrU/edit?usp=drivesdk)
- [Cuaderno público del proyecto en Kaggle](https://www.kaggle.com/code/piacastrogalaz/estudio-de-caso-bellabeat-leaf)

## Datos y licencia
- **Conjunto de datos:** *FitBit Fitness Tracker Data* (Mobius / Kaggle), disponible bajo dominio público (CC0). No contiene datos personales ni confidenciales.
- **Licencia del repositorio:** El código y la documentación de este proyecto se distribuyen bajo la licencia **MIT** (ver archivo `LICENCE`).
