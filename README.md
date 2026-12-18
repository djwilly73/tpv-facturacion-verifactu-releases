<div align="center">

# 🧾 FactuWill

**TPV · Facturación · Encargos · Repartos**

Aplicación de escritorio para Windows — punto de venta, facturas con Veri\*factu,
pedidos de clientes por campaña e informes de producción.

[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)]()
[![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)]()
[![License](https://img.shields.io/badge/Licencia-Privada-lightgrey)]()

</div>

---

## ⬇️ Descargar

Los instaladores están en **[Releases](../../releases)** — descarga el archivo de la última versión.

| Archivo | Tamaño | Para quién |
|---------|--------|------------|
| **`FactuWill-Setup-X.Y.Z.exe`** | ~60 MB | ⭐ **Recomendado** — instalador completo |
| `FactuWill-X.Y.Z-publish.zip` | ~104 MB | Alternativa sin instalador |
| `FacturaWill.exe` | ~155 MB | Solo si ya tienes las DLLs junto al exe |

> No necesitas instalar .NET: todo va incluido (**autocontenido**).

### 🚀 Instalación con el instalador (recomendado)

1. Ejecuta `FactuWill-Setup-X.Y.Z.exe`
2. Siguiente → Instalar *(se instala en tu usuario, no pide administrador)*
3. Listo — acceso directo en el escritorio y menú inicio

Incluye desinstalador en *Configuración → Aplicaciones* de Windows.

### 📦 Instalación manual (ZIP)

1. Descomprime `FactuWill-X.Y.Z-publish.zip` en la carpeta que quieras
2. Ejecuta `FacturaWill.exe`

**Actualizaciones automáticas**: la app comprueba sola si hay versión nueva al arrancar
y te ofrece actualizar con un clic. No hay que hacer nada más.

---

## ✨ Qué incluye

| Módulo | Descripción |
|--------|-------------|
| 🛒 **TPV** | Punto de venta con tickets ESC/POS y apertura de cajón |
| 📄 **Documentos** | Facturas, albaranes y presupuestos con 3 plantillas de diseño |
| 📦 **Catálogo** | Productos con stock, precios, EAN-13, códigos por proveedor y mermas |
| 👥 **Clientes** | Base de clientes con NIF, direcciones y datos fiscales |
| 📋 **Encargos** | Pedidos por campaña con numeración propia, vales, tickets e informes de producción |
| 🚚 **Repartos** | Entregas a domicilio con firma digital en el móvil y parte PDF para transportistas |
| 📅 **Informes** | Informe diario de demanda, por campaña y de compras — imprimibles en A4 |
| 🏷️ **Etiquetas** | Diseño e impresión de etiquetas en rejilla A4 |
| 🔍 **Escáner** | Recepción de albaranes/facturas de proveedor por códigos de barras |
| 📊 **Veri\*factu** | Registro encadenado SHA-256 y exportación CSV para la AEAT (RD 1007/2023) |
| 📥 **Importación** | Migración desde Factusol — acepta CSV, Excel y **ZIP** |

---

## 🗂️ Estructura del repositorio

```
tpv-facturacion-verifactu-releases/
├── README.md          ← este archivo
└── Releases/          ← instaladores y ejecutables por versión (assets)
```

> 💡 El **código fuente** es privado y vive en
> [`tpv-facturacion-verifactu`](https://github.com/djwilly73/tpv-facturacion-verifactu).
> Este repositorio público existe solo para distribuir las actualizaciones.

---

<div align="center">

**Hecho con ❤️ para gestión de floristería y comercio**

</div>