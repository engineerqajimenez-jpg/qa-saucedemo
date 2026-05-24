# 🧪 QA Portfolio — Sauce Demo

Proyecto de pruebas manuales sobre la aplicación web [Sauce Demo](https://www.saucedemo.com), una tienda de e-commerce diseñada específicamente para practicar testing de software.

---

## 👤 Autor

**Jose Jimenez**  
QA Engineer en formación  
📅 Mayo 2026

---

## 🎯 Objetivo del proyecto

Validar las funcionalidades principales de Sauce Demo aplicando técnicas de QA manual: diseño de casos de prueba, ejecución, reporte de bugs y documentación de evidencias.

---

## 🗂️ Estructura del repositorio

```
qa-saucedemo/
├── README.md
├── test-plan/
│   └── plan-de-pruebas.md        ← alcance, entorno y criterios
├── test-cases/
│   ├── TC-login.md               ← 6 casos de prueba
│   └── TC-carrito-checkout.md    ← 8 casos de prueba
├── bug-reports/
│   └── bug-reports.md            ← bugs encontrados con evidencia
└── evidence/
    └── (screenshots por caso)
```

---

## 📋 Módulos probados

| Módulo | Casos de prueba | Resultado |
|---|---|---|
| Login | 6 | ✅ |
| Carrito | 4 | ✅ |
| Checkout | 4 | ✅ |
| **Total** | **14** | |

---

## 🐛 Bugs encontrados

| ID | Título | Severidad | Estado |
|---|---|---|---|
| BUG-001 | Imágenes incorrectas en catálogo con `problem_user` | Media | 🔴 Abierto |
| BUG-002 | Botón Add to Cart no agrega productos con `problem_user` | Alta | 🔴 Abierto |

---

## 🛠️ Herramientas utilizadas

- **Navegador:** Google Chrome
- **Documentación:** Markdown / VS Code
- **Control de versiones:** Git / GitHub
- **Capturas:** Windows Snipping Tool

---

## 📚 Tipos de prueba aplicados

- ✅ Pruebas funcionales manuales
- ✅ Pruebas de camino feliz (Happy Path)
- ✅ Pruebas negativas (campos vacíos, credenciales inválidas)
- ✅ Pruebas de casos borde (Edge Cases)
- ✅ Pruebas exploratorias

---

## 🚀 Cómo revisar este proyecto

1. Empieza por [`test-plan/plan-de-pruebas.md`](./test-plan/plan-de-pruebas.md) para entender el alcance
2. Revisa los casos de prueba en la carpeta [`test-cases/`](./test-cases/)
3. Consulta los bugs documentados en [`bug-reports/bug-reports.md`](./bug-reports/bug-reports.md)
4. Las evidencias visuales están en la carpeta [`evidence/`](./evidence/)

---

## 📈 Con este proyecto aprendi 

- Diseño de planes de prueba y casos de prueba con formato profesional
- Identificación y documentación de bugs con pasos reproducibles
- Diferencia entre severidad y prioridad en el reporte de defectos
- Organización de un proyecto QA en GitHub como portafolio
