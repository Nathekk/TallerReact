# Taller React · Catálogo
Version de node : v26.10.0
https://github.com/Nathekk/TallerReact-

### Ejercicio 1.1
* Limite definitivo: 430.000
* Tiempo aproximado: entre 2-3ms aprox
* Equipo: Windows 11
* Navegador: Microsoft Edge

### Ejercicio 1.2
* Render App: 1
* Cálculo de catálogo: 1
* Catálogo: 3.398193359375 ms
* Render Summary: 1
* Render ProductList: 1
* Summary | mount | 1.10 ms
* ProductList | mount | 8.60 ms

App.tsx:93 Render App: 2
Cálculo de catálogo: 2
Catálogo: 2.626953125 ms
Render Summary: 2
Render ProductList: 2
Summary | update | 0.70 ms
ProductList | update | 4.10 ms

Render App: 3
Cálculo de catálogo: 3
Catálogo: 1.30712890625 ms
Render Summary: 3
Render ProductList: 3
Summary | update | 0.60 ms
ProductList | update | 4.40 ms

Render App: 4
Cálculo de catálogo: 4
Catálogo: 4.10205078125 ms
Render Summary: 4
Render ProductList: 4
Summary | update | 0.60 ms
ProductList | update | 3.70 ms

Render App: 5
Cálculo de catálogo: 5
Catálogo: 6.053955078125 ms
Render Summary: 5
Render ProductList: 5
Summary | update | 0.60 ms
ProductList | update | 3.20 ms

Render App: 6
Cálculo de catálogo: 6
Catálogo: 1.369873046875 ms
Render Summary: 6
Render ProductList: 6
Summary | update | 0.40 ms
ProductList | update | 3.80 ms

|Fase   | App   | calculate   | Summary  | ProductList  |
|---|---|---|---|---|
| Inicial  | 5  | 5  | 5  | 5  |
| memo en ambos hijos  |   |   |   |   |
| + useMemo  |   |   |   |   |
| + useCallback  |   |   |   |   |

| Fase  | Primer cálculo  | Tiempos de los 5 clics  | Media(ms)  |
|---|---|---|---|
| Inicial  | 3,39  | 2,63; 1,31; 4,10; 6,05; 1,37  | 3,09  |
| memo  |   |   |   |
| +useMemo  |   |   |   |
| +useCallback  |   |   |   |


### Explica qué estado del padre cambia al pulsar Cambiar padre +1.
Cambia seconds, el estado del reloj, incrementándose en una unidad por cada clic

### Q1. ¿Por qué se ejecuta calculate si solo cambia el reloj?

### Q2. ¿Se ha modificado necesariamente el DOM de Summary? Distingue cálculo, render y commit. Incluye una captura de consola de la situación inicial.

### Q3. ¿Por qué no se puede afirmar que un cálculo ausente tarda 0 ms? ¿Por qué dos mediciones del mismo cálculo pueden ser diferentes?

## Tabla A. Ejecuciones adicionales tras cinco clics


## Tabla B. Tiempos de cálculo en milisegundos


### Recarga, pulsa Cambiar padre +1 y observa Render Summary. Cambia la categoría: debe actualizarse. ¿Por qué? category es una cadena y su valor cambia únicamente al seleccionar otra categoría

###  Q4. Escribe los cuatro resultados de Object.is y explica cada uno. 

### Q5. ¿Por qué memo funciona con Summary pero todavía no con ProductList? Aporta una captura posterior a la modificación.

### Q6. Explica memo frente a useMemo con tus palabras. 

### Q7. ¿Qué fallo has observado con las dependencias vacías? ¿Por qué incluir seconds sería contraproducente? 

### Q8. ¿Por qué ProductList todavía puede ejecutarse al cambiar el reloj?

### Q9. ¿Qué conserva useCallback? Justifica sus dependencias en add. 

### Q10. Explica ambos experimentos de ruptura de identidad. 

### Q11. ¿Por qué no tiene sentido aplicar useCallback automáticamente a todas las funciones?


```bash
npm install
npm run dev
```
Abre la URL que aparece en terminal y F12 → Consola. El reloj comienza pausado. Pulsa Cambiar padre +1 o Iniciar reloj. Cambia la categoría para comprobar un recálculo legítimo. El tiempo mostrado es el del último cálculo, no el del render completo. Los logs cuentan ejecuciones; Profiler mide trabajo de render, no modificaciones DOM.

El proyecto inicial no usa las cuatro APIs estudiadas. Buscar/Cancelar tiene un fallo intencionado y Enfocar está pendiente. La carga artificial es únicamente didáctica. No se activa StrictMode ni React Compiler para aislar las mediciones; en aplicaciones reales conviene StrictMode. Recarga tras editar para comparar desde cero. Si la carga es demasiado baja, aumenta 3500000 a 15000000.

Documentación: https://es.react.dev/reference/react/memo · https://es.react.dev/reference/react/useMemo · https://es.react.dev/reference/react/useCallback · https://es.react.dev/reference/react/useRef

## Estilos con Emotion
El proyecto utiliza JavaScript (JSX), `@emotion/react` y `@emotion/styled`. Los estilos están en `src/styles.js`; los componentes estilizados se declaran fuera de App para conservar su identidad entre renders. No se necesita configuración especial de JSX porque se usa `styled` y el componente `Global`. Los ejercicios y las mediciones de la guía siguen siendo los mismos.
