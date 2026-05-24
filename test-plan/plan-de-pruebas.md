# Plan de Pruebas — Sauce Demo
**Proyecto:** qa-saucedemo  
**Versión:** 1.0  
**Autor:** Jose Jimenez  
**Fecha:** Mayo 2026  

---

## 1. Objetivo

Validar las funcionalidades principales de la aplicación web [Sauce Demo](https://www.saucedemo.com) para garantizar que un usuario puede iniciar sesión, navegar el catálogo, gestionar el carrito y completar una compra de forma correcta.

---

## 2. Alcance

### ✅ Lo que SÍ vamos a probar
| Módulo | Descripción |
|---|---|
| Login | Acceso con credenciales válidas e inválidas |
| Catálogo | Visualización y ordenamiento de productos |
| Carrito | Agregar, eliminar y revisar productos |
| Checkout | Completar el flujo de compra |
| Logout | Cerrar sesión correctamente |

### ❌ Lo que NO vamos a probar
- Pasarela de pago real (la app es un simulador)
- Performance / carga
- Seguridad avanzada

---

## 3. Tipos de prueba

- **Pruebas funcionales manuales** — flujos principales y casos borde
- **Pruebas de regresión** — re-ejecutar casos críticos tras cambios
- **Pruebas exploratorias** — navegación libre buscando comportamientos inesperados

---

## 4. Criterios de entrada

- Tener acceso a https://www.saucedemo.com
- Credenciales de prueba disponibles (ver sección 6)
- Navegador Chrome actualizado

---

## 5. Criterios de salida

- 100% de los casos de prueba ejecutados
- 0 bugs críticos abiertos
- Todos los bugs encontrados documentados con evidencia

---

## 6. Datos de prueba

| Usuario | Contraseña | Tipo |
|---|---|---|
| `standard_user` | `secret_sauce` | Usuario normal ✅ |
| `locked_out_user` | `secret_sauce` | Usuario bloqueado 🔒 |
| `problem_user` | `secret_sauce` | Usuario con errores visuales ⚠️ |
| `performance_glitch_user` | `secret_sauce` | Usuario con lentitud simulada 🐢 |

---

## 7. Entorno de prueba

| Campo | Detalle |
|---|---|
| URL | https://www.saucedemo.com |
| Navegador | Chrome (última versión) |
| Sistema Operativo | Windows / macOS |
| Dispositivo | Desktop |

---

## 8. Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| App caída o sin mantenimiento | Baja | Alto | Usar versión local si es necesario |
| Cambio en la UI sin aviso | Media | Medio | Revisar locators antes de automatizar |

---

## 9. Cronograma estimado

| Fase | Actividad | Tiempo estimado |
|---|---|---|
| 1 | Plan de pruebas | ✅ Listo |
| 2 | Casos de prueba: Login | 1 hora |
| 3 | Casos de prueba: Carrito y Checkout | 2 horas |
| 4 | Ejecución y reporte de bugs | 2 horas |
| 5 | Subida a GitHub | 1 hora |

---

## 10. Entregables

- [x] Plan de pruebas
- [x] Casos de prueba por módulo
- [x] Reporte de bugs
- [x] Evidencias (screenshots)
- [x] README del proyecto
