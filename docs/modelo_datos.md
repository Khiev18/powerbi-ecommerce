# 📐 Documentación del Modelo de Datos

## Diagrama de Relaciones (Star Schema)

```
                    DimCalendario
                         │
                         │ Fecha
                         │
DimClientes ──────── FactVentas ──────── DimProductos
            ClienteID           ProductoID
```

---

## Tablas

### FactVentas (Tabla de Hechos)
| Campo | Tipo | Descripción |
|-------|------|-------------|
| OrderID | Texto | ID único de la orden |
| Fecha | Fecha | Fecha de la transacción |
| ClienteID | Texto | FK → DimClientes |
| ProductoID | Texto | FK → DimProductos |
| Cantidad | Número | Unidades vendidas |
| PrecioUnitario | Decimal | Precio por unidad |
| Descuento | Decimal | % de descuento (0.0 a 1.0) |
| MontoTotal | Decimal | Monto final de la venta |
| Canal | Texto | Web / App Móvil / Marketplace |
| Estado | Texto | Completado / Devuelto / En proceso |

### DimClientes (Dimensión)
| Campo | Tipo | Descripción |
|-------|------|-------------|
| ClienteID | Texto | PK |
| Nombre | Texto | Nombre completo |
| Ciudad | Texto | Ciudad del cliente |
| País | Texto | País |
| Segmento | Texto | Premium / Estándar / Básico |
| FechaRegistro | Fecha | Fecha de alta |

### DimProductos (Dimensión)
| Campo | Tipo | Descripción |
|-------|------|-------------|
| ProductoID | Texto | PK |
| Nombre | Texto | Nombre del producto |
| Categoría | Texto | Electrónica / Muebles / Accesorios |
| Precio | Decimal | Precio de lista |
| Marca | Texto | Marca |
| Stock | Número | Unidades en stock |

### DimCalendario (Dimensión de Tiempo)
| Campo | Tipo | Descripción |
|-------|------|-------------|
| Fecha | Fecha | PK |
| Año | Número | Año |
| Mes | Número | Número del mes (1-12) |
| NombreMes | Texto | Nombre completo del mes |
| Trimestre | Texto | Q1 / Q2 / Q3 / Q4 |
| Semana | Número | Número de semana ISO |
| DiaSemana | Texto | Nombre del día |
| EsFinDeSemana | Binario | 1 = Sí, 0 = No |

---

## Relaciones
| Desde | Campo | Hacia | Tipo |
|-------|-------|-------|------|
| FactVentas | Fecha | DimCalendario | Many to One |
| FactVentas | ClienteID | DimClientes | Many to One |
| FactVentas | ProductoID | DimProductos | Many to One |
