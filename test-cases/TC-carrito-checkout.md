# Casos de Prueba — Módulo: Carrito y Checkout

**Proyecto:** qa-saucedemo  
**Módulo:** Carrito / Checkout  
**Autor:** Jose Jimenez
**Fecha:** Mayo 2026

\---

## Resumen

|Total casos|Ejecutados|✅ Pasaron|❌ Fallaron|⏭️ Bloqueados|
|-|-|-|-|-|
|8|8|7|1|0|

\---

## TC-007 — Agregar un producto al carrito

|Campo|Detalle|
|-|-|
|**ID**|TC-007|
|**Módulo**|Carrito|
|**Tipo**|Happy Path|
|**Prioridad**|Alta|

**Precondiciones:**

* Haber iniciado sesión con `standard\_user`
* Estar en la página del catálogo (`/inventory.html`)

**Pasos:**

1. Hacer clic en **Add to cart** en cualquier producto
2. Observar el ícono del carrito en la esquina superior derecha

**Resultado esperado:**  
El ícono del carrito muestra el número `1`. El botón del producto cambia a **Remove**.

**Resultado real:** El ícono del carrito mostró el número `1`. El botón del producto cambió a **Remove**.
**Estado:** ✅ Pasó
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-008 — Agregar múltiples productos al carrito

|Campo|Detalle|
|-|-|
|**ID**|TC-008|
|**Módulo**|Carrito|
|**Tipo**|Happy Path|
|**Prioridad**|Media|

**Precondiciones:**

* Haber iniciado sesión con `standard\_user`
* Estar en la página del catálogo

**Pasos:**

1. Hacer clic en **Add to cart** en el primer producto
2. Hacer clic en **Add to cart** en un segundo producto
3. Hacer clic en **Add to cart** en un tercer producto
4. Observar el ícono del carrito

**Resultado esperado:**  
El ícono del carrito muestra el número `3`.

**Resultado real:** El ícono del carrito mostró el número `3`. 
**Estado:** ✅ Pasó 
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-009 — Eliminar un producto del carrito

|Campo|Detalle|
|-|-|
|**ID**|TC-009|
|**Módulo**|Carrito|
|**Tipo**|Happy Path|
|**Prioridad**|Alta|

**Precondiciones:**

* Haber iniciado sesión con `standard\_user`
* Tener al menos 1 producto en el carrito

**Pasos:**

1. Hacer clic en el ícono del carrito
2. Hacer clic en **Remove** en el producto que deseas eliminar
3. Observar el carrito

**Resultado esperado:**  
El producto desaparece del carrito. Si era el único producto, el ícono del carrito deja de mostrar número.

**Resultado real:** El producto desapareció del carrito. 

**Estado:** ✅ Pasó  
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-010 — Continuar comprando desde el carrito

|Campo|Detalle|
|-|-|
|**ID**|TC-010|
|**Módulo**|Carrito|
|**Tipo**|Happy Path|
|**Prioridad**|Media|

**Precondiciones:**

* Haber iniciado sesión con `standard\_user`
* Tener al menos 1 producto en el carrito
* Estar en la página del carrito (`/cart.html`)

**Pasos:**

1. Hacer clic en el botón **Continue Shopping**

**Resultado esperado:**  
El sistema regresa al catálogo de productos. Los productos ya agregados al carrito mantienen el botón **Remove**.

**Resultado real:** El sistema regresó al catálogo de productos. 
**Estado:** ✅ Pasó 
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-011 — Iniciar checkout con productos en el carrito

|Campo|Detalle|
|-|-|
|**ID**|TC-011|
|**Módulo**|Checkout|
|**Tipo**|Happy Path|
|**Prioridad**|Alta|

**Precondiciones:**

* Haber iniciado sesión con `standard\_user`
* Tener al menos 1 producto en el carrito
* Estar en la página del carrito

**Pasos:**

1. Hacer clic en el botón **Checkout**

**Resultado esperado:**  
El sistema redirige al formulario de información del comprador (`/checkout-step-one.html`).

**Resultado real:** El sistema redirigió al formulario de información del comprador (`/checkout-step-one.html`). 
**Estado:** ✅ Pasó  
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-012 — Completar checkout con datos válidos

|Campo|Detalle|
|-|-|
|**ID**|TC-012|
|**Módulo**|Checkout|
|**Tipo**|Happy Path|
|**Prioridad**|Alta|

**Precondiciones:**

* Estar en el formulario de checkout (`/checkout-step-one.html`)

**Pasos:**

1. Ingresar `Jose` en el campo *First Name*
2. Ingresar `Jimenez` en el campo *Last Name*
3. Ingresar `12345` en el campo *Zip/Postal Code*
4. Hacer clic en **Continue**
5. Revisar el resumen de la orden
6. Hacer clic en **Finish**

**Resultado esperado:**  
El sistema muestra la pantalla de confirmación con el mensaje *"Thank you for your order!"* y la URL cambia a `/checkout-complete.html`.

**Resultado real:** El sistema mostró la pantalla de confirmación con el mensaje *"Thank you for your order!"* y la URL cambió a `/checkout-complete.html`. 
**Estado:** ✅ Pasó  
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-013 — Intentar checkout con campos vacíos

|Campo|Detalle|
|-|-|
|**ID**|TC-013|
|**Módulo**|Checkout|
|**Tipo**|Negativo / Edge Case|
|**Prioridad**|Alta|

**Precondiciones:**

* Estar en el formulario de checkout (`/checkout-step-one.html`)

**Pasos:**

1. Dejar todos los campos vacíos
2. Hacer clic en **Continue**

**Resultado esperado:**  
Se muestra el mensaje de error: *"First Name is required"*. No se avanza al siguiente paso.

**Resultado real:** Se mostró el mensaje de error: *"First Name is required"*. No se avanzó al siguiente paso. 
**Estado:** ✅ Pasó  
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-014 — Cancelar checkout y volver al carrito

|Campo|Detalle|
|-|-|
|**ID**|TC-014|
|**Módulo**|Checkout|
|**Tipo**|Happy Path|
|**Prioridad**|Media|

**Precondiciones:**

* Estar en el formulario de checkout (`/checkout-step-one.html`)

**Pasos:**

1. Hacer clic en el botón **Cancel**

**Resultado esperado:**  
El sistema regresa a la página del carrito (`/cart.html`). Los productos siguen en el carrito.

**Resultado real:** El sistema regresó a la página del carrito (`/cart.html`). Los productos siguen en el carrito. 
**Estado:** ✅ Pasó  
**Evidencia:** *(adjuntar screenshot)*

\---

## Historial de ejecución

|Fecha|Ejecutado por|Versión app|Resultado global|
|-|-|-|-|
|5/24/2026|Jose Jimenez|v1.0 / saucedemo.com|8/8 — ✅ Pasaron|



