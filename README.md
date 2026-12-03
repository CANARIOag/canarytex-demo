<div align="center">

# 🐤 CANARYTEX · ERP para empresas textiles

**Sistema de gestión web para distribuidoras que venden telas por rollo.**
Diseñado, programado, implementado y mantenido por [Alejandro Gabba](https://github.com/CANARIOag).

`Python` `FastAPI` `SQLAlchemy` `Alembic` `PostgreSQL` `JavaScript` `Chart.js` `Linux`

</div>

> **Nota:** este repositorio es una vitrina. El sistema está **en producción** y lo usan empresas todos los días,
> por eso el código fuente es privado. Todas las capturas son de una **base de demostración con datos inventados**
> (clientes, direcciones, CUIT y montos ficticios).

🎬 **Video de 40 segundos:** [video/CANARYTEX_demo.mp4](video/CANARYTEX_demo.mp4)

---

## ¿Qué problema resuelve?

Una distribuidora textil no vende "unidades": vende **rollos** de un artículo, color y partida, cada uno con su peso o
metraje. Con planillas de Excel es fácil vender dos veces el mismo rollo, perder la trazabilidad o no saber cuánto debe
cada cliente. CANARYTEX ordena todo el circuito: **stock → pedido → salida → remito → cobranza → caja → reportes**.

## Módulos

| | |
|---|---|
| ![Inicio](capturas/01_inicio.png) | ![Stock](capturas/02_stock.png) |
| **Centro de comando:** indicadores del día, facturación, margen, cliente y artículo top. | **Stock por rollo:** artículo, color, partida, peso/metros y depósito, con trazabilidad FIFO. |
| ![Pedidos](capturas/03_pedidos.png) | ![Salidas](capturas/04_salidas.png) |
| **Pedidos anticipados:** cada pedido reserva rollos concretos, para no vender dos veces lo mismo. | **Salidas:** programación de envíos por día, transporte y flete, con confirmación del peso real. |
| ![Clientes](capturas/05_clientes.png) | ![Caja](capturas/06_caja.png) |
| **Clientes:** datos, vendedor, transporte y direcciones; importación desde Excel. | **Caja en pesos y dólares:** cobranzas, gastos, controles y saldos. |
| ![Remitos](capturas/07_historial_remitos.png) | ![Precios](capturas/08_precios.png) |
| **Remitos y rótulos:** PDF del remito y rótulos para impresora térmica. | **Lista de precios por escala**, con piso mínimo y auditoría. |
| ![Estadísticas](capturas/09_estadisticas.png) | ![Reporte de stock](capturas/10_reporte_stock.png) |
| **Estadísticas:** ventas, gastos, producción y deuda por antigüedad. | **Reporte de stock:** disponible, reservado y vendido por artículo y color. |

## Cómo está hecho

- **Backend:** Python + **FastAPI**, ORM **SQLAlchemy**, migraciones con **Alembic**, autenticación con **JWT** y límite de intentos.
- **Base de datos:** **PostgreSQL**, con modelo de rollos individuales, reservas, remitos, cuentas corrientes y auditoría.
- **Frontend:** HTML, CSS y **JavaScript** sin framework, con **Chart.js** para los gráficos.
- **Documentos:** remitos en PDF y rótulos para impresora térmica.
- **Integraciones:** importación de listas de precios desde **PDF y Excel**, avisos por **WhatsApp**.
- **Infraestructura:** servidor **Linux (VPS)**, servicio administrado con systemd, **backups automáticos diarios** y tareas programadas (APScheduler).
- **Trabajo real:** relevamiento con los usuarios, migración de datos desde Excel, capacitación y soporte diario.

## Contacto

¿Te interesa el sistema o mi perfil como desarrollador?

[![Email](https://img.shields.io/badge/agabba72@gmail.com-c14438?style=for-the-badge&logo=gmail&logoColor=white)](mailto:agabba72@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-alejandro--gabba-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alejandro-gabba/)
[![Portfolio](https://img.shields.io/badge/Portafolio-MSN%2FXP-1f57a0?style=for-the-badge&logo=githubpages&logoColor=white)](https://canarioag.github.io/portafolio/)

<sub>© Alejandro Gabba. Las capturas y el video se muestran solo con fines de portafolio; no se otorga licencia de uso del software.</sub>
