# Simulador Interactivo de Pruebas de Hipótesis

Aplicación web de una sola página (sin dependencias) que resuelve problemas de pruebas de hipótesis de una muestra expresados en lenguaje natural.

## Uso
Abre `simulador-pruebas-hipotesis.html` en cualquier navegador moderno.

## Modelos soportados
- Medias con σ conocida (Z)
- Medias con σ desconocida (t de Student, gl = n−1; Z con s si n≥30, indicando la aproximación)
- Proporciones (Z, con verificación np₀≥5 y n(1−p₀)≥5)
- Error tipo II (β y potencia) y tamaño de muestra requerido

## Funciones pedagógicas
- Procedimiento clásico de 5 pasos con decisión e interpretación gerencial
- Parser de lenguaje natural y datos crudos (calcula n, x̄ y s automáticamente)
- Estadísticos clicables, gráfica interactiva con tooltips
- Asistente Estadístico (chat), Constructor de Hipótesis y comparador Antes vs. Después
