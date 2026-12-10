# Balance térmico de la central General James M. Gavin

Artículo del grupo sobre el ciclo regenerativo con recalentamiento. Incluye los balances de energía, las interpolaciones por pendiente y el estudio de sensibilidad.

[Abrir las gráficas](https://smal2025.github.io/balance-termico-gavin/) · [Leer el artículo en PDF](articulo/Articulo_Gavin_IEEE.pdf) · [Descargar el Word editable](articulo/Articulo_Gavin_IEEE.docx)

## Cómo colaborar

Para señalar un error o sugerir una mejora, [abre una incidencia](https://github.com/smal2025/balance-termico-gavin/issues/new). Indica la sección, tabla o estado, el valor actual y tu propuesta. Para corregir un cálculo, incluye los dos nodos de tabla y las unidades.

Para enviar un cambio, crea un *fork*, edita los archivos en una rama y abre un *pull request* hacia `main`. Para coordinar cambios en Word, abre primero una incidencia con la sección que editarás.

## Archivos y cálculo

- `index.html` contiene las gráficas de los estados interpolados.
- `articulo/` contiene el manuscrito en formato IEEE.
- `modelo/` contiene el programa y sus resultados en CSV.

Desde la carpeta del repositorio, instala la dependencia y ejecuta el cálculo con Python:

```sh
python -m pip install -r requirements.txt
python modelo/modelo_ciclo_Gavin_interpolacion_manual.py   # tablas, interpolaciones y caso base
python modelo/verificacion_y_sensibilidad.py               # segunda ley, caso corregido y barridos
python -m unittest discover tests                          # comprobaciones
```

Los programas escriben los CSV en `modelo/`. Para redibujar el diagrama T-s y la sensibilidad, instala `matplotlib` y ejecuta `python modelo/graficas.py`.

## Resultados

| Caso | Trabajo neto (kJ/kg) | Eficiencia térmica |
|---|---:|---:|
| A. Condiciones del diagrama de Urieli | 1179,92 | 46,36 % |
| B. Estados t8 y 7 corregidos por segunda ley | 1178,19 | 46,26 % |

En el caso A, la extracción t8 (8 MPa, 350 °C) queda por debajo de la expansión isentrópica y el trabajo de la bomba de condensado es menor que el reversible. El caso B corrige ambos estados. Los barridos parten del caso B y mantienen constantes las eficiencias isentrópicas de las turbinas.
