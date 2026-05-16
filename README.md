# Búsqueda Secuencial (Linear Search)

Descripción

La **búsqueda secuencial** (o lineal) es el algoritmo de búsqueda más simple y directo. Recorre cada elemento de una lista **uno por uno**, desde la primera posición hasta encontrar el valor objetivo o llegar al final sin éxito.

No requiere que la lista esté ordenada, lo que la hace universalmente aplicable pero potencialmente costosa en listas grandes.

```
Lista:  [43, 78, 12, 91, 55, 34, 7, 60, ...]
         ↑            ↑
       Inicio     ¿Es 91? →  ¡Encontrado en índice 3!
```

---

## Cómo ejecutar

### Requisitos
- Python **3.10+** (usa type hints con `tuple[int, int]`)
- Archivo `datos.txt` en la misma carpeta que el script

### Instalación y uso

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/busqueda-secuencial.git
cd busqueda-secuencial

# Ejecutar el programa (usa datos.txt por defecto)
python busqueda_secuencial.py

# O especificando un archivo distinto
python busqueda_secuencial.py mi_archivo.txt
```

### Ejemplo de sesión

```
════════════════════════════════════════════════════════════
    BÚSQUEDA SECUENCIAL 
════════════════════════════════════════════════════════════

  Cargando datos desde: 'datos.txt'...
    50,000 números cargados en 23.41 ms
    Rango de valores: min=1  |  max=999,999

  Ingresa el número a buscar: 47382

────────────────────────────────────────────────────────────
  Número buscado  : 47,382
────────────────────────────────────────────────────────────
    ENCONTRADO
    Primera posición  : índice 31,204  (elemento #31,205)
    Ocurrencias totales: 1
────────────────────────────────────────────────────────────
    Comparaciones realizadas : 31,205 de 50,000
    [█████████████████████░░░░░░░░░░░░░░░░░░░] 62.4%
    Porcentaje recorrido     : 62.41%
     Tiempo de búsqueda       : 1.8203 ms
────────────────────────────────────────────────────────────
```

---

##  Estructura del repositorio

```
busqueda-secuencial/
├── busqueda_secuencial.py   # Implementación principal
├── datos.txt                # Archivo con 50,000 números
└── README.md                # Este documento
```

---

##  Análisis de Complejidad

### Notación Big-O

| Caso | Complejidad | Descripción |
|------|-------------|-------------|
| **Mejor caso** | O(1) | El elemento buscado está en la **primera posición** |
| **Caso promedio** | O(n/2) ≈ O(n) | El elemento está aproximadamente **a la mitad** de la lista |
| **Peor caso** | O(n) | El elemento está al **final** o **no existe** en la lista |

### Complejidad espacial

| Recurso | Complejidad |
|---------|-------------|
| **Espacio** | O(1) | Solo se necesita una variable para el índice actual — no se crea ninguna copia de la lista |

### Análisis matemático

Para una lista de **n = 50,000** elementos:

- **Mejor caso:** 1 comparación *(elemento en índice 0)*
- **Promedio:** ~25,000 comparaciones *(n/2)*
- **Peor caso:** 50,000 comparaciones *(elemento no existe)*

Con Python ejecutándose a ~10 millones de comparaciones simples por segundo:

| Escenario | Comparaciones | Tiempo estimado |
|-----------|---------------|-----------------|
| Mejor caso | 1 | ~0.0001 ms |
| Caso promedio | 25,000 | ~2.5 ms |
| Peor caso | 50,000 | ~5.0 ms |

> Los tiempos reales varían según CPU, caché del procesador y carga del sistema.

---

##  Casos de Uso: ¿Cuándo es mejor usarlo?

###  Úsalo cuando…

| Situación | Razón |
|-----------|-------|
| La lista **no está ordenada** | Es el único método que no requiere orden previo |
| La lista es **pequeña** (< 1,000 elementos) | La diferencia de rendimiento con otros métodos es despreciable |
| El elemento buscado está **al inicio** con frecuencia | En el mejor caso es O(1) |
| Se necesita buscar en **datos de flujo** (streaming) | No requiere cargar ni indexar todos los datos antes |
| Se busca en **listas enlazadas** | Las listas enlazadas no permiten acceso aleatorio, solo secuencial |
| Se necesita encontrar **todas las ocurrencias** | Continuar el recorrido es natural e inmediato |
| Es una solución **rápida de implementar** | Ideal para prototipos o código temporal |

###  Evítalo cuando…

- La lista tiene **más de ~10,000 elementos** y la búsqueda se repite con frecuencia.
- Los datos **ya están ordenados** → usa Búsqueda Binaria.
- Necesitas **miles de búsquedas por segundo** → considera tablas hash.

---

##  Comparativa: Búsqueda Secuencial vs Búsqueda Binaria

| Característica |  Búsqueda Secuencial |  Búsqueda Binaria |
|----------------|------------------------|----------------------|
| **Complejidad peor caso** | O(n) | O(log n) |
| **Complejidad mejor caso** | O(1) | O(1) |
| **Requiere lista ordenada** |  No |  Sí |
| **Estructura de datos** | Cualquiera | Solo acceso aleatorio (arrays) |
| **Comparaciones con n=50,000** | Hasta 50,000 | Hasta 16 |
| **Facilidad de implementación** |  Muy fácil |  Moderada |
| **Espacio extra** | O(1) | O(1) iterativa / O(log n) recursiva |
| **Funciona con duplicados** |  Sí (todos) |  Solo primero |

### Visualización del costo (n = 50,000)

```
Comparaciones
50,000 │ ██████████████████████████ Secuencial - Peor caso
25,000 │ █████████████             Secuencial - Caso promedio
   17  │ █                         Binaria    - Peor caso
    1  │ █                         Ambas      - Mejor caso
       └─────────────────────────────────────────────────▶
                                                    n elementos
```

> **Conclusión:** Para listas desordenadas, la búsqueda secuencial es la única opción viable.  
> Para listas ordenadas y grandes, la búsqueda binaria es vastamente superior.

---

##  Pseudocódigo

```
ALGORITMO BusquedaSecuencial(lista, objetivo):
    PARA i ← 0 HASTA longitud(lista) - 1 HACER
        SI lista[i] = objetivo ENTONCES
            RETORNAR i          ← Posición encontrada
        FIN SI
    FIN PARA
    RETORNAR -1                 ← No encontrado
FIN ALGORITMO
```

---

##  Equipo

| Integrante | Rol |
|------------|-----|
| [Ricardo Emir Pech Tec] | Implementación Python |
| [Josué Jared Vázquez Dzul] | Documentación y README |
| [Gadiel Isaí Pech Basulto] | Video explicativo |
