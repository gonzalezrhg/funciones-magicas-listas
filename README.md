# Funciones Mágicas · Las Listas — Ejemplos

Ejemplos del libro **FUNCIONES {M}ÁGICAS – Las Listas: Las funciones secuenciales donde nacen (y se iteran) tus colecciones de datos**, de **Rafael González B.** (Microsoft MVP).

Cada ejercicio del libro está aquí como una consulta de Power Query. Puedes abrirla, ver el resultado y modificarla para probar variaciones. Todos los datos son ficticios.

## Qué contiene

Un proyecto de Power BI Desktop en formato **PBIP** (Power BI Project):

```
Mini Guia Funciones_Listas.pbip              ← el archivo que se abre
Mini Guia Funciones_Listas.SemanticModel/    ← el modelo: las consultas y sus tablas
Mini Guia Funciones_Listas.Report/           ← el informe (vacío; los ejemplos están en las consultas)
```

## Cómo abrirlo

1. Descarga el repositorio con el botón verde **Code → Download ZIP** y descomprímelo. Si usas Git, también puedes clonarlo.
2. Abre `Mini Guia Funciones_Listas.pbip` con **Power BI Desktop**. Necesitas una versión reciente; si tu versión no reconoce el formato, revisa en *Archivo → Opciones y configuración → Opciones → Características en versión preliminar* que esté activada la opción de proyectos de Power BI (.pbip).
3. Ve a **Inicio → Transformar datos** para abrir el Editor de Power Query. En el panel de consultas, a la izquierda, verás una carpeta por guía del libro.
4. Selecciona una consulta y abre el **Editor avanzado** para ver el código completo del ejercicio.

Las tablas ya vienen tipificadas. Si cambias un ejemplo, usa **Cerrar y aplicar** para ver el resultado también en la vista de datos.

## Dónde está cada ejemplo

Cada consulta se llama `Prefijo_EjN_Descripción` o `Prefijo_ExtraX_Descripción`, igual que los ejercicios del libro (Ejercicio 1 a 3 y Ejercicios extra A y B).

| Guía | Funciones | Carpeta de consultas | Prefijo |
|---|---|---|---|
| 2.1 | List.Sum, List.Count, List.Max, List.Min, List.Average | `List.Sum_Count_Max_Min` | `Agregacion_` |
| 2.2 | List.Transform | `List.Transform` | `Transform_` |
| 2.3 | List.Select | `List.Select` | `Select_` |
| 2.4 | List.Contains, List.ContainsAny, List.ContainsAll | `List.Contains` | `Contains_` |
| 2.5 | List.PositionOf, List.PositionOfAny | `List.PositionOf` | `PositionOf_` |
| 2.6 | List.Zip | `List.Zip` | `Zip_` |
| 2.7 | List.Distinct | `List.Distinct` | `Distinct_` |
| 2.8 | List.Sort | `List.Sort` | `Sort_` |
| 2.9 | List.Difference, List.Intersect, List.Union | `List.Difference_Intersect_Union` | `Conjuntos_` |
| 2.10 | List.Numbers, List.Dates | `List.Numbers_Dates` | `Generadoras_` |
| 2.11 | List.Combine | `List.Combine` | `Combine_` |
| 2.12 | List.Accumulate | `List.Accumulate` | `Accumulate_` |
| 2.13 | List.Buffer | `List.Buffer` | `Buffer_` |
| 2.14 | List.TransformMany | `List.TransformMany` | `TransformMany_` |
| 2.15 | List.Generate | `List.Generate` | `Generate_` (incluye `Generate_Fibonacci`) |
| 2.16 | Funciones complementarias | `Complementarias` | `Comp_` |
| Apéndice A | Criterios de comparación y de igualdad | `Apéndice Criterios` | `Apendice_` |

Algunos detalles:

- **Guía 2.1:** las consultas `Agregacion_*` devuelven registros, por lo que se ven en el Editor de Power Query pero no se cargan como tablas. En la misma carpeta están `Montos` y `Pedidos`, los datos base que usan varias guías.
- **Funciones complementarias y Apéndice A:** cada tabla tiene dos columnas, la expresión y su resultado, con una fila por ejemplo.
- **Guía 2.13:** las tres consultas `Buffer_ExtraA_*` son la prueba de rendimiento del libro (10000 filas cada una). Su actualización tarda bastante más que la del resto, y es justamente lo que el ejemplo quiere mostrar.

## Leer el código sin abrir Power BI

El formato PBIP guarda cada consulta como texto, así que puedes leer el código directamente en GitHub:

- `Mini Guia Funciones_Listas.SemanticModel/definition/tables/` tiene un archivo `.tmdl` por ejercicio, con su código M en la sección `partition`.
- `Mini Guia Funciones_Listas.SemanticModel/definition/expressions.tmdl` tiene las consultas de la guía 2.1 y los datos base.

## Licencia

Los ejemplos se publican bajo licencia MIT (ver `LICENSE`): puedes usarlos, copiarlos y adaptarlos en tus propios proyectos. El texto, las infografías y el diseño del libro no forman parte de este repositorio.

## Autor

**Rafael González B.** · Microsoft MVP · Autor de *La {M}agia de Power Query*, *Recetas {M}ágicas* y de la colección *Funciones {M}ágicas*.
