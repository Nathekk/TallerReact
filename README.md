# Taller React · Catálogo
Version de node : v26.10.0
https://github.com/Nathekk/TallerReact-

### Explica qué estado del padre cambia al pulsar Cambiar padre +1.
Cambia seconds, el estado del reloj, incrementándose en una unidad por cada clic

### Q1. ¿Por qué se ejecuta calculate si solo cambia el reloj?

### Q2. ¿Se ha modificado necesariamente el DOM de Summary? Distingue cálculo, render y commit. Incluye una captura de consola de la situación inicial.

### Q3. ¿Por qué no se puede afirmar que un cálculo ausente tarda 0 ms? ¿Por qué dos mediciones del mismo cálculo pueden ser diferentes?

## Tabla A. Ejecuciones adicionales tras cinco clics
|Fase   | App   | calculate   | Summary  | ProductList  |
|---|---|---|---|---|
| Inicial  |   |   |   |   |
| memo en ambos hijos  |   |   |   |   |
| + useMemo  |   |   |   |   |
| + useCallback  |   |   |   |   |

## Tabla B. Tiempos de cálculo en milisegundos

| Fase  | Primer cálculo  | Tiempos de los 5 clics  | Media(ms)  |
|---|---|---|---|
| Inicial  |   |   |   |
| memo  |   |   |   |
| +useMemo  |   |   |   |
| +useCallback  |   |   |   |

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
