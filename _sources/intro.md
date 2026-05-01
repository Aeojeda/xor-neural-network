# Neural Networks: XOR Training from Scratch

**Actividad práctica — Seminario de Profundización I**
**Maestría en Estadística Aplicada · Universidad del Norte**
**Período 202610 · Prof. Dr. rer. nat. Humberto Llinás Solano**

---

## Objetivo

Consolidar la comprensión matemática y computacional del entrenamiento de redes neuronales
mediante una implementación manual y reproducible del ejemplo XOR.

**Restricción explícita:** no se permite usar keras, tensorflow, torch, sklearn.neural_network
ni ninguna herramienta de diferenciación automática. Todo se implementa desde cero con NumPy.

## Arquitectura de la red

$$\text{Entradas: } x_1, x_2 \quad \xrightarrow{W^{[1]}, b^{[1]}} \quad \text{Capa oculta: } h_1, h_2 \quad \xrightarrow{W^{[2]}, b^{[2]}} \quad \text{Salida: } \hat{y}$$

- **Función de activación:** Sigmoide $\sigma(z) = \frac{1}{1+e^{-z}}$
- **Función de pérdida:** MSE $L = \frac{1}{2}(y - \hat{y})^2$
- **Optimizador:** Gradient Descent con tasa de aprendizaje fija

## Observación de entrenamiento base

$$x_1 = 0, \quad x_2 = 1, \quad y = 1 \quad \text{(XOR(0,1) = 1)}$$

## Estructura del libro

| Cap | Sección | Contenido |
|-----|---------|-----------|
| 1 | §1 | Tercera época manual (paso a paso) |
| 2 | §2 | Automatización 10-20 épocas |
| 3 | §3 | Análisis gráfico del entrenamiento |
| 4 | §4 | Sensibilidad a parámetros iniciales |
| 5 | §5 | Entrenamiento con 2 observaciones |
| 6 | §6 | Comparación e interpretación |
| 7 | §7 | Reflexión conceptual |
| 8 | §8 | Tabla XOR completa (4 observaciones) |

## Reproducibilidad

```bash
pip install numpy pandas matplotlib seaborn jupyter-book
jupyter-book build xor_book/
```
