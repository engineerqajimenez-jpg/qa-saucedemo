# Reporte de Bugs — Sauce Demo

**Proyecto:** qa-saucedemo  
**Autor:** Jose Jimenez  
**Fecha:** Mayo 2026

---

## Resumen

| ID | Título | Módulo | Severidad | Estado |
|---|---|---|---|---|
| BUG-001 | Imagen incorrecta en productos con problem_user | Catálogo | Media | 🔴 Abierto |
| BUG-002 | Botón Add to Cart no funciona con problem_user | Carrito | Alta | 🔴 Abierto |
| BUG-003 | No permite agregar todos los artículos al carrito | Catálogo | Alta | 🔴 Abierto |

---

## BUG-001 — Imagen incorrecta en productos con problem_user

### Información general

| Campo | Detalle |
|---|---|
| **ID** | BUG-001 |
| **Título** | Todas las imágenes del catálogo muestran la misma foto con problem_user |
| **Módulo** | Catálogo |
| **Severidad** | Media |
| **Prioridad** | Media |
| **Estado** | 🔴 Abierto |
| **Reportado por** | Jose Jimenez |
| **Fecha** | Mayo 2026 |

### Entorno

| Campo | Detalle |
|---|---|
| **URL** | https://www.saucedemo.com/inventory.html |
| **Navegador** | Chrome (última versión) |
| **Sistema Operativo** | Windows |
| **Usuario de prueba** | `problem_user` / `secret_sauce` |

### Pasos para reproducir

1. Ir a https://www.saucedemo.com
2. Iniciar sesión con `problem_user` y contraseña `secret_sauce`
3. Observar las imágenes de los productos en el catálogo

### Resultado esperado
Cada producto debe mostrar su propia imagen representativa y diferente entre sí.

### Resultado real
Todos los productos muestran exactamente la misma imagen (una foto de un perro/bulldog). Las imágenes no corresponden a ninguno de los productos listados.

### Evidencia
📸 `BUG-001-imagenes-incorrectas.png`

### Notas adicionales
- Este bug solo ocurre con el usuario `problem_user`
- Con `standard_user` las imágenes se muestran correctamente
- No afecta la funcionalidad de compra, solo la experiencia visual

---

## BUG-002 — Botón Add to Cart no funciona con problem_user

### Información general

| Campo | Detalle |
|---|---|
| **ID** | BUG-002 |
| **Título** | El botón "Add to cart" no agrega productos al carrito con problem_user |
| **Módulo** | Carrito |
| **Severidad** | Alta |
| **Prioridad** | Alta |
| **Estado** | 🔴 Abierto |
| **Reportado por** | Jose Jimenez |
| **Fecha** | Mayo 2026 |

### Entorno

| Campo | Detalle |
|---|---|
| **URL** | https://www.saucedemo.com/inventory.html |
| **Navegador** | Chrome (última versión) |
| **Sistema Operativo** | Windows |
| **Usuario de prueba** | `problem_user` / `secret_sauce` |

### Pasos para reproducir

1. Ir a https://www.saucedemo.com
2. Iniciar sesión con `problem_user` y contraseña `secret_sauce`
3. Hacer clic en **Add to cart** en cualquier producto
4. Observar el ícono del carrito y el botón del producto

### Resultado esperado
El contador del carrito aumenta a `1` y el botón cambia a **Remove**.

### Resultado real
El botón cambia visualmente a **Remove** pero el contador del carrito permanece en `0`. Al entrar al carrito, está vacío — el producto no fue agregado realmente.

### Evidencia
📸 `BUG-002-boton-add-to-cart-paso1.png` ← antes de hacer clic  
📸 `BUG-002-boton-add-to-cart-paso2.png` ← después de hacer clic (carrito vacío)

### Notas adicionales
- Afecta a todos los productos del catálogo con este usuario
- Con `standard_user` el comportamiento es correcto
- Severidad Alta porque impide completar el flujo de compra

---

## BUG-003 — No permite agregar todos los artículos al carrito

### Información general

| Campo | Detalle |
|---|---|
| **ID** | BUG-003 |
| **Título** | No permite agregar más de 3 artículos al carrito con problem_user |
| **Módulo** | Catálogo |
| **Severidad** | Alta |
| **Prioridad** | Alta |
| **Estado** | 🔴 Abierto |
| **Reportado por** | Jose Jimenez |
| **Fecha** | 05/24/2026 |

### Entorno

| Campo | Detalle |
|---|---|
| **URL** | https://www.saucedemo.com/inventory.html |
| **Navegador** | Chrome (última versión) |
| **Sistema Operativo** | Windows |
| **Usuario de prueba** | `problem_user` / `secret_sauce` |

### Pasos para reproducir

1. Ir a https://www.saucedemo.com/inventory.html con `problem_user`
2. Hacer clic en **Add to cart** en más de 3 productos — el botón debería cambiar a **Remove**
3. Abrir el carrito y verificar los productos agregados

### Resultado esperado
Todos los productos seleccionados deben aparecer en el carrito exitosamente.

### Resultado real
No se agregan más de 3 productos al carrito. Los demás botones cambian visualmente pero los productos no se registran.

### Evidencia
📸 `BUG-003-limite-carrito.png`

### Notas adicionales
- Solo ocurre con `problem_user`
- Con `standard_user` se pueden agregar los 6 productos sin problema
- Severidad Alta porque limita el flujo de compra
