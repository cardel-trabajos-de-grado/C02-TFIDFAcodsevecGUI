# TFIDFAcodsevecGUI

Versión de TFIDFAcodsevec con una pantalla donde se marcan los síntomas de un perro y se obtiene un diagnóstico presuntivo.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Análisis comparativo de dos sistemas expertos para el apoyo diagnóstico veterinario en los caninos (ACODSEVEC) |
| Autores | Carlos Andrés Cabrera Matabajoy, Christian David Noreña Valencia |
| Director | Joshua David Triana Madrid |
| Codirector | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2016 |
| Repositorios del trabajo | [C02-Acodsevec](https://github.com/cardel-trabajos-de-grado/C02-Acodsevec): clasificador en Java con conteo de síntomas<br>[C02-TFIDFAcodsevec](https://github.com/cardel-trabajos-de-grado/C02-TFIDFAcodsevec): variante con pesos TF-IDF<br>[C02-TFIDFAcodsevecGUI](https://github.com/cardel-trabajos-de-grado/C02-TFIDFAcodsevecGUI): variante TF-IDF con pantalla de diagnóstico<br>[C02-RLMacodsevec](https://github.com/cardel-trabajos-de-grado/C02-RLMacodsevec): prototipo en Python con regresión lineal múltiple |
| Repositorio original | [Christian1994/TFIDFAcodsevecGUI](https://github.com/Christian1994/TFIDFAcodsevecGUI) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C02-acodsevec-web/ |

## De qué trata

El trabajo compara una red neuronal y un clasificador de documentos para apoyar el diagnóstico veterinario en perros. La descripción general, con las enfermedades, los datos y los resultados, está en [C02-Acodsevec](https://github.com/cardel-trabajos-de-grado/C02-Acodsevec).

Esta es la última de las tres aplicaciones en Java. Usa el clasificador TF-IDF de [C02-TFIDFAcodsevec](https://github.com/cardel-trabajos-de-grado/C02-TFIDFAcodsevec) y agrega la consulta de casos nuevos. En el código, la función que la atiende se presenta como la prueba con el veterinario experto.

## Cómo funciona

1. `Entrenar` calcula la matriz TF-IDF con el 80 % de las 463 historias clínicas.
2. El usuario marca los síntomas en un panel con 140 opciones.
3. `Diagnosticar` compara esos síntomas con cada enfermedad y muestra la de mayor similitud en un mensaje que empieza por "El canino puede tener". Hay que marcar dos síntomas como mínimo.
4. `Probar` y `Estadísticas` evalúan el clasificador con las historias que no se usaron para entrenar y escriben el resultado en la ventana.

Las pruebas cíclicas de las versiones anteriores no están en esta.

## Tecnologías

Java 8, Swing, NetBeans con Ant y el generador aleatorio `MersenneTwisterFast`, de terceros.

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `src/logica/DatasetLogica.java` | Clasificador y función de diagnóstico |
| `src/modelo/` | Historias clínicas y su clase |
| `src/vista/` | Ventana con el panel de síntomas |
| `src/mersennetwister/` | Generador aleatorio |

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

Se abre la carpeta en NetBeans, con Java 8 o superior, y se ejecuta `vista.DatasetVista`, o se usa Ant:

```bash
ant run
```

Antes de diagnosticar hay que entrenar, porque la consulta usa la matriz que produce el entrenamiento.

## Resultados

El documento del trabajo (sección 6.3) compara el clasificador TF-IDF con el diagnóstico de un veterinario en nueve casos de una clínica de Tuluá. Coincidieron seis, el 66,67 %. Dos de los casos eran de enfermedades que el sistema no conocía, *Staphylococcus* y ataxia, y el clasificador les asignó otra.

## Limitaciones

- El sistema siempre propone una sola enfermedad entre las once que conoce, sin un umbral mínimo de similitud.
- Las historias clínicas y los síntomas están escritos en el código.
- El repositorio no guarda los reportes de las pruebas y no hay pruebas automáticas.

## Licencia

El repositorio no declara licencia.
