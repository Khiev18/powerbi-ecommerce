# 📊 E-Commerce Analytics — Power BI + DAX

Dashboard completo de análisis de ventas para una tienda online con datos de 2024.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

---

## 📁 Estructura del Proyecto

```
powerbi-ecommerce/
├── data/               # Datos fuente en CSV
│   ├── ventas.csv      # 1,600+ transacciones del año 2024
│   ├── clientes.csv    # 20 clientes de Latinoamérica y España
│   ├── productos.csv   # 15 productos de tecnología y muebles
│   └── calendario.csv  # Tabla de fechas completa
├── dax/                # Medidas DAX documentadas
│   ├── medidas_ventas.dax
│   ├── medidas_clientes.dax
│   └── medidas_productos.dax
├── docs/               # Documentación del modelo
│   └── modelo_datos.md
├── screenshots/        # Capturas del dashboard
└── dashboard.pbix      # Archivo Power BI
```

---

## 📐 Modelo de Datos (Star Schema)

```
DimCalendario ──────┐
DimClientes   ──── FactVentas ──── DimProductos
```

---

## 📈 KPIs y Métricas

| Área | Métricas |
|------|----------|
| **Ventas** | Total, YTD, MTD, MoM%, YoY% |
| **Clientes** | Activos, LTV, Retención, Recurrentes |
| **Productos** | Ranking, Contribución %, Margen |
| **Operaciones** | Ticket promedio, Tasa devolución |

---

## 🚀 Cómo usar este proyecto

1. Clona el repositorio
2. Abre `dashboard.pbix` en Power BI Desktop
3. Actualiza las rutas de los CSV en **Transformar datos**
4. Recarga los datos

---

## 🛠️ Tecnologías

- **Power BI Desktop** — Visualización
- **DAX** — Cálculos y medidas
- **Star Schema** — Modelo de datos

---

## 👤 Autor

Anaiz — [LinkedIn](#) · [GitHub](https://github.com/Khiev18)
