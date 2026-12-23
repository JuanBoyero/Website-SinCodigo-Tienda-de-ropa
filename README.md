<div align="center">

  # SINCÓDIGO
  ### `I N D U M E N T A R I A`

  **Prototipo interactivo Mobile-First de tienda de ropa urbana y contemporánea.**

  <br />

  ![Status](https://img.shields.io/badge/Estado-Prototipo_Interactivo-0b1320?style=for-the-badge)
  ![Design](https://img.shields.io/badge/Diseño-Mobile_First-6e737b?style=for-the-badge)
  ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
  ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=0b1320)

</div>

---

## Sobre el Proyecto

Este repositorio contiene el modelo de layout y prototipo funcional de la vista **mobile** para **SINCÓDIGO INDUMENTARIA**, diseñado a partir de la identidad visual de la marca. 

El objetivo principal es ofrecer una experiencia de compra ágil, minimalista y enfocada en el producto, simulando un entorno nativo móvil (enmarcado en formato smartphone cuando se visualiza desde escritorio y adaptable a pantalla completa en teléfonos).

---

## Paleta de Colores & Identidad

El diseño del layout respeta los tonos y el estilo tipográfico del logotipo original:

| Color | Código Hex | Uso en la interfaz |
| :--- | :---: | :--- |
| **Azul Medianoche** | `#0b1320` | Tipografía principal, logotipo, botones de acción y header/footer |
| **Gris Pizarra** | `#6e737b` | Detalle vertical del logo (`GO`), subtítulos y etiquetas secundarias |
| **Blanco Puro** | `#ffffff` | Fondo principal y tarjetas de producto |
| **Gris Humo** | `#f5f5f5` | Fondos de sección, barra de búsqueda y contenedores de talles |

---

## Características Principales

* **Marco Smartphone Responsive:** En monitores de escritorio se presenta centrado dentro de un frame estilo móvil; en dispositivos móviles ocupa el `100%` del viewport de forma nativa.
* **Identidad en Header y Footer:** Recreación fiel del logotipo con tipografía condensada, el bloque vertical `GO` y el espaciado amplio en `INDUMENTARIA`.
* **Catálogo Interactivo:**
  * Filtro dinámico por categorías deslizables (*Remeras, Buzos, Pantalones, Accesorios*).
  * Selector de talles integrado directamente en cada tarjeta de producto.
* **Buscador Desplegable:** Barra de búsqueda rápida accesible desde el encabezado.
* **Carrito Lateral (Drawer):** Cálculo automático en tiempo real de subtotal, costo de envío y total de compra.
* **Newsletter:** Formulario de suscripción en el pie de página para novedades y lanzamientos.

---

## Estructura del Repositorio

```text
sincodigo-mobile-layout/
├── index.html          # Prototipo completo (HTML + CSS + JS en un solo archivo)
├── assets/
│   └── logo.jpg        # Logotipo original de SINCÓDIGO INDUMENTARIA
└── README.md           # Documentación del proyecto
