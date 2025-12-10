
# Inspección del Proyecto mediante SonarQube

## Reporte de Refactorización y Calidad de Código: Music Catalog Service

Este documento detalla las intervenciones realizadas para resolver la deuda técnica identificada por **SonarQube**, enfocándose en la seguridad de tipos, la reducción de la complejidad cognitiva y el cumplimiento de estándares modernos de Java (17+).

---

## 1. Seguridad de Tipos y Controladores

### Eliminación de Comodines en `ResponseEntity`
* **Incidencia:** El uso de `ResponseEntity<?>` impedía al compilador validar el tipo de retorno, devolviendo un `Object` genérico que rompe la varianza y dificulta el consumo de la API.
* **Solución:** Se reemplazó por el tipo invariante `ResponseEntity<Object>` o clases DTO específicas.
* **Beneficio:** Mejora el contrato de la API y permite una validación de tipos más robusta.

### Centralización de Literales (Constantes)
* **Incidencia:** Repetición manual de la cadena `"error"` en múltiples métodos, lo cual es propenso a errores durante refactorizaciones.
* **Solución:** Se implementó una constante privada para estandarizar las respuestas:
    ```java
    private static final String ERROR_KEY = "error";
    ```

---

## 2. Gestión de Complejidad Cognitiva

Se aplicó el patrón **Extract Method** en métodos que excedían el umbral de complejidad de 15 puntos, dividiendo funciones monolíticas en responsabilidades granulares.



### Refactorización de `calculateArtistSales` (De 25 a < 15)
Se detectó un patrón de "código en flecha" (anidamiento profundo) que dificultaba el mantenimiento.
* **Solución:** 1. Introducción de la clase interna `SalesStats` para encapsular los acumuladores.
    2. Extracción de lógica de filtrado a `processOrder`.
    3. Extracción de cálculo matemático a `processOrderItem`.

### Refactorización de `FeaturedContentService`
* **Solución:** Se separaron las validaciones, la resolución de metadatos (Canción vs Álbum) y el cálculo del orden de visualización en métodos privados independientes, reduciendo la carga cognitiva significativamente.

---

## 3. Lógica Segura y Estructuras de Control

### Evaluación Segura de Booleans
* **Incidencia:** Evaluar un objeto `Boolean` directamente (`if (isActive)`) provocaba riesgo de `NullPointerException` si el valor en base de datos era nulo.
* **Solución:** Uso de `Boolean.TRUE.equals(isActive)`.
* **Simplificación:** Se eliminaron bloques `if-then-else` redundantes para devolver una única sentencia lógica:
    ```java
    // Antes
    if (condicion) return false;
    return true;
    
    // Después (Correcto)
    return !condicion;
    ```

### Eliminación de Try-Catch e Ifs Anidados
* **Operadores Ternarios:** Se desglosaron los ternarios anidados en bloques `if-else` claros para mejorar la lectura del flujo de nombres de artistas.
* **Try-Catch:** Se extrajo el envío de notificaciones individuales al método `notifySingleFollower`, eliminando el anidamiento de bloques de excepción y asegurando que un fallo individual no detenga el proceso masivo.

---

## 4. Modernización de Sintaxis (Java 16/17+)

### Optimización de Streams
* **Cambio:** Sustitución de `.collect(Collectors.toList())` por el método directo `.toList()`.
* **Beneficio:** Código más conciso y generación de **listas inmutables** por defecto, lo que previene modificaciones accidentales del estado en capas superiores.

---

## Impacto en las Métricas de Calidad

| Métrica | Estado Anterior | Estado Actual |
| :--- | :--- | :--- |
| **Complejidad Cognitiva (Máx)** | 35 | **14** |
| **Seguridad de Nulos** | Riesgo de NPE | **Safe Unboxing** |
| **Seguridad de Tipos** | Débil (`<?>`) | **Fuerte (Invariante)** |
| **Mantenibilidad** | Alta Deuda | **Alta (Modular)** |

## Captura de resolución de Inicidencias

![Captura de pantalla 2025-12-10 100111.png](https://github.com/Adriken160/proyecto-gps-25-26-ga01-adrian/blob/Capturas-Wiki/Captura%20de%20pantalla%202025-12-10%20100111.png)