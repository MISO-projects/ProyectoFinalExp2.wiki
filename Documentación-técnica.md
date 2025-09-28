# MediSupply — Documentación técnica MVP

> **Estado:** Mockups navegables en Figma  
> **Sistema de diseño:** Material Design 3 (M3)  
> **Referencia visual unificada:** **Style Tile** (colores, tipografía, botones, links, iconografía)  
> **Tipografía:** Roboto (ver Style Tile para tamaños y usos)

---

## 1) Objetivo
Entregar un **MVP** consistente y accesible para **Web y Mobile**, cubriendo catálogo, ventas, inventario, logística y monitoreo, con una base de diseño única (Style Tile + MD3)

---

## 2) Alcance (MVP)

### 2.1 Web
- **Catálogo:** productos (creación individual y **carga masiva**), proveedores.  
- **Ventas:** vendedores y planes de venta.  
- **Operaciones:** inventario (consulta + **registrar ingreso**) y logística (rutas).  
- **Monitoreo:** reportes de vendedores y **alertas** de inventario.

### 2.2 Mobile
**Fuerza de ventas**
- Consulta de clientes e historial.
- **Ruta de visitas** por fecha y registro de visita (geolocalización, notas, evidencia).
- **Creación de pedido** con consulta de inventario en tiempo real y ETA.
- Captura/uso de video para **recomendaciones**.

**Clientes institucionales**
- **Registro** y autenticación.  
- **Creación de pedido** (selección de productos y fechas).  
- **Estado de pedidos** y **entregas programadas** (seguimiento).

---

## 3) Diseño, theming y librerías
- **Material Design 3** como base para Web y Mobile.  
- **Material Theme Builder**: el color **acento** del Style Tile se utiliza como *seed*; la paleta tonal resultante asegura contraste AA (los botones pueden usar un tono derivado más oscuro).  
- **Style Tile** = single source of truth para **paleta**, **tipografías** y **ejemplos de botones/links**. Se comparten entre Web y Mobile (variables de color, roles `primary/secondary/surface/on*`).

---

## 4) Arquitectura de información

### 4.1 Web (sidebar)
- **Catálogo** → Productos, Proveedores  
- **Ventas** → Vendedores, Planes de venta  
- **Operaciones** → Inventario, Logística  
- **Monitoreo y alertas** → Reportes de vendedores, Alertas de inventario  
*(Login/Registro fuera del menú; dashboard opcional con cards y KPIs.)*

### 4.2 Mobile (Bottom Nav · 4 tabs)
- **Clientes**.  
- **Inventario**.  
- **Rutas**.
- **Pedidos**.

---

## 5) Accesibilidad y responsive
- **Web:** contraste AA, foco visible, estados hover/pressed/disabled, contenedor máx. ~1200px.  
- **Mobile:** safe areas iOS/Android, tamaño táctil ≥48dp.

---

## 6) Activos y librería
- **Style Tile** (paleta, tipografías, ejemplos de botones/links).  
- **Logo** en SVG.  
- **Figma**:  
  - *Style Tile*  
  - *Components* (botones, inputs, tablas/listas, cards, navegación)  
  - *Screens* (Web + Mobile)

---

*Este documento resume criterios, organización y convenciones de diseño para implementar el MVP de MediSupply en Web y Mobile. Para detalles de colores/tamaños/variantes, consultar el **Style Tile**.*
