# Casos de Prueba — Módulo: Login

**Proyecto:** qa-saucedemo  
**Módulo:** Login  
**Autor:** Jose Jimenez 
**Fecha:** Mayo 2026

\---

## Resumen

|Total casos|Ejecutados|✅ Pasaron|❌ Fallaron|⏭️ Bloqueados|
|-|-|-|-|-|
|6|6|6|0|0|

> Actualiza esta tabla cada vez que ejecutes las pruebas.

\---

## TC-001 — Login exitoso con usuario válido

|Campo|Detalle|
|-|-|
|**ID**|TC-001|
|**Módulo**|Login|
|**Tipo**|Happy Path|
|**Prioridad**|Alta|

**Precondiciones:**

* Estar en https://www.saucedemo.com
* No haber iniciado sesión previamente

**Pasos:**

1. Ingresar `standard\_user` en el campo *Username*
2. Ingresar `secret\_sauce` en el campo *Password*
3. Hacer clic en el botón **Login**

**Resultado esperado:**  
El sistema redirige al catálogo de productos (`/inventory.html`) y muestra la lista de items disponibles.

**Resultado real:** El sistema redirigio al catalogo de productos (/inventory.html) y se mostro la lista de items disponibles con exito.
**Estado:** ✅ Pasó 
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-002 — Login con contraseña incorrecta

|Campo|Detalle|
|-|-|
|**ID**|TC-002|
|**Módulo**|Login|
|**Tipo**|Negativo|
|**Prioridad**|Alta|

**Precondiciones:**

* Estar en https://www.saucedemo.com

**Pasos:**

1. Ingresar `standard\_user` en el campo *Username*
2. Ingresar `password\_incorrecto` en el campo *Password*
3. Hacer clic en el botón **Login**

**Resultado esperado:**  
Se muestra el mensaje de error: *"Username and password do not match any user in this service"*. El usuario permanece en la pantalla de login.

**Resultado real:** Se mostró el mensaje de error: *"Username and password do not match any user in this service"*. El usuario permanece en la pantalla de login. 
**Estado:** ✅ Pasó  
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-003 — Login con campos vacíos

|Campo|Detalle|
|-|-|
|**ID**|TC-003|
|**Módulo**|Login|
|**Tipo**|Negativo / Edge Case|
|**Prioridad**|Media|

**Precondiciones:**

* Estar en https://www.saucedemo.com

**Pasos:**

1. Dejar ambos campos vacíos
2. Hacer clic en el botón **Login**

**Resultado esperado:**  
Se muestra el mensaje: *"Username is required"*. No se realiza ninguna redirección.

**Resultado real:** Se mostró el mensaje: *"Username is required"*. No se realizó ninguna redirección.
**Estado:** ✅ Pasó 
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-004 — Login con usuario bloqueado

|Campo|Detalle|
|-|-|
|**ID**|TC-004|
|**Módulo**|Login|
|**Tipo**|Negativo|
|**Prioridad**|Alta|

**Precondiciones:**

* Estar en https://www.saucedemo.com

**Pasos:**

1. Ingresar `locked\_out\_user` en el campo *Username*
2. Ingresar `secret\_sauce` en el campo *Password*
3. Hacer clic en el botón **Login**

**Resultado esperado:**  
Se muestra el mensaje: *"Sorry, this user has been locked out."*. El usuario no puede acceder.

**Resultado real:** Se mostró el mensaje: *"Sorry, this user has been locked out."*. El usuario no pudo acceder. 
**Estado:** ✅ Pasó 
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-005 — Login solo con username (sin contraseña)

|Campo|Detalle|
|-|-|
|**ID**|TC-005|
|**Módulo**|Login|
|**Tipo**|Edge Case|
|**Prioridad**|Media|

**Precondiciones:**

* Estar en https://www.saucedemo.com

**Pasos:**

1. Ingresar `standard\_user` en el campo *Username*
2. Dejar el campo *Password* vacío
3. Hacer clic en el botón **Login**

**Resultado esperado:**  
Se muestra el mensaje: *"Password is required"*. No se realiza ninguna redirección.

**Resultado real:** Se mostró el mensaje: *"Password is required"*. No se realizó ninguna redirección.
**Estado:** ✅ Pasó   
**Evidencia:** *(adjuntar screenshot)*

\---

## TC-006 — Logout exitoso

|Campo|Detalle|
|-|-|
|**ID**|TC-006|
|**Módulo**|Login|
|**Tipo**|Happy Path|
|**Prioridad**|Media|

**Precondiciones:**

* Haber iniciado sesión con `standard\_user`

**Pasos:**

1. Hacer clic en el ícono de menú (☰) en la esquina superior izquierda
2. Hacer clic en **Logout**

**Resultado esperado:**  
El sistema redirige de vuelta a la pantalla de login (`/`). La sesión queda cerrada.

**Resultado real:** El sistema redirigió de vuelta a la pantalla de login (`/`). La sesión quedó cerrada.
**Estado:** ✅ Pasó  
**Evidencia:** *(adjuntar screenshot)*

\---

## Historial de ejecución

|Fecha|Ejecutado por|Versión app|Resultado global|
|-|-|-|-|
|05/23/2026|Jose Jimenez|v1.0 / saucedemo.com|6/6  ✅ Pasaron  |



