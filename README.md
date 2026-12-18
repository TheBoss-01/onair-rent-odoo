# OnAir Rent – SGE con Odoo 19 en Docker

Proyecto de **Sistemas de Gestión Empresarial (2º DAM)**: despliegue y configuración de un sistema de gestión empresarial con **Odoo 19 Community** y **PostgreSQL 16** en Docker, para una empresa ficticia.

## La empresa

**OnAir Rent S.L.** alquila equipos (cámaras, micrófonos, iluminación y PCs) a streamers, creadores de contenido y empresas de eventos en Valencia.

| Dato | Valor |
|---|---|
| Razón social | OnAir Rent S.L. |
| NIF | ESB12345674 |
| Dirección | Calle de Colón 24, Local 3, 46004 Valencia |
| Teléfono | +34 960 123 456 |

<img src="Logos/logo_onair_rent.png" alt="Logo de OnAir Rent" width="400">

## Arquitectura

```
┌──────────────┐      red interna de Docker      ┌──────────────────┐
│  odoo:19     │  ─────────────────────────────▶ │  postgres:16     │
│  puerto 8069 │                                 │  servicio "db"   │
└──────┬───────┘                                 └────────┬─────────┘
       │ volumen odoo-data                                │ volumen db-data
       ▼ (adjuntos, sesiones)                             ▼ (base de datos)
```

- **db**: PostgreSQL, donde se guardan todos los datos de Odoo.
- **odoo**: el servidor de Odoo. Se conecta a la base de datos con `HOST: db`.
- **Volúmenes nombrados** (`db-data` y `odoo-data`): los datos se conservan aunque se paren o se borren los contenedores.

## Puesta en marcha

Requisito: Docker Desktop.

```bash
docker compose up -d      # arrancar
docker compose down       # parar (los datos se mantienen)
```

Abrir `http://localhost:8069` y crear la base de datos `onair` con el país **España**, para que se cargue el plan contable español con IVA del 21 %.

> ⚠️ No usar `docker compose down -v`: el `-v` borra los volúmenes y con ellos todos los datos.

**Prueba de persistencia:** después de `docker compose down` y `docker compose up -d`, la empresa, los usuarios, los productos y los pedidos siguen ahí.

## Módulos instalados

| Módulo | Papel |
|---|---|
| **Ventas** (principal) | Presupuestos y pedidos de alquiler |
| **Inventario** | Stock de los equipos: salen con la entrega y vuelven con la devolución |
| **Facturación** | Facturas y registro de cobros |
| **CRM** | Oportunidades comerciales antes del presupuesto |

## Usuarios y roles

| Usuario | Rol | Permisos |
|---|---|---|
| Administrador | Administrador | Acceso total y ajustes |
| Daniel Soto | Comercial | Ventas y CRM (todos los documentos), Facturación y crear contactos |
| Marta Ruiz | Almacén | Inventario |
| Lucía Gómez | Cliente (Portal) | Solo ve sus propios presupuestos y facturas en el portal |

## Cómo se modela el alquiler

Odoo Community no incluye el módulo de Alquiler (es de Enterprise), así que se ha resuelto con funciones estándar:

1. Cada equipo es un **producto almacenable** a 0 €, que lleva el stock.
2. Cada equipo tiene un **servicio** "Alquiler X (día)" con el precio por día. **La cantidad es el número de días** (por unidad).
3. En el pedido se ponen las dos líneas: el servicio, que es lo que se cobra, y el equipo, que es lo que sale del almacén.
4. Cuando el cliente devuelve el material, se hace **Devolver** sobre la entrega y el stock vuelve al almacén.

### Catálogo

| Equipo | Stock | Alquiler/día |
|---|---|---|
| Sony ZV-E10 | 3 | 35 € |
| Micrófono Shure SM7B | 4 | 15 € |
| Rode Wireless GO II | 4 | 12 € |
| Kit de iluminación LED | 3 | 12 € |
| Aro de luz 18" | 5 | 8 € |
| Elgato Stream Deck | 4 | 10 € |
| Capturadora Elgato 4K60 HDR | 3 | 12 € |
| PC de streaming | 2 | 60 € |

### Clientes de ejemplo

- **Grandes Eventos Turia S.L.**: empresa de eventos.
- **Álex Navarro**: streamer particular.
- **Lucía Gómez**: clienta con acceso al portal.

## Flujo completo (demo)

Ejemplo: Grandes Eventos Turia alquila 2 cámaras Sony ZV-E10 y 2 micrófonos Shure SM7B durante 3 días.

1. **CRM**: se crea la oportunidad (300 €) y se mueve a *Calificado*.
2. **Presupuesto**: desde la oportunidad, con 6 días-unidad de cada alquiler y 2 unidades de cada equipo. Total: 300 € + 21 % de IVA = **363 €**.
3. **Pedido**: al confirmar el presupuesto, la oportunidad queda ganada.
4. **Entrega**: al validarla, el stock baja (Sony 3 → 1 y Shure 4 → 2).
5. **Factura**: se crea desde el pedido y se confirma.
6. **Cobro**: con *Pagar*, la factura queda pagada.
7. **Devolución**: *Devolver* sobre la entrega, con la cantidad completa, y *Validar*. El stock vuelve a 3 y 4.

## Estructura del repositorio

```
├── docker-compose.yml   # servicios Odoo + PostgreSQL y volúmenes
├── Logos/               # logos de OnAir Rent y del cliente
├── Productos/           # imágenes del catálogo
└── Usuarios/            # fotos de los usuarios
```

## Autoría

Proyecto de grupo de Sistemas de Gestión Empresarial, 2º DAM.
