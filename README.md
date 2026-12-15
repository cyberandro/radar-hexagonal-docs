# Radar-Hexagonal (R-HEXAGONAL)

Herramienta interna de **inteligencia comercial y análisis de precios/demanda** para el mercado colombiano, que consume **exclusivamente la API oficial de Mercado Libre** (`api.mercadolibre.com`, sitio `MCO`) mediante autenticación **OAuth 2.0** con alcance de solo lectura.

---

## 🎯 Propósito

- Análisis privado de **rangos de precios de mercado** por categoría y región (Colombia).
- Seguimiento de **tendencias de categorías** y disponibilidad de stock en tiempo real.
- Apoyo a decisiones de compra/venta basadas en datos públicos de Mercado Libre.
- **Uso interno únicamente** — sin redistribución de datos ni almacenamiento de información personal de terceros.

---

## 🔐 Autenticación y alcance

| Flujo OAuth 2.0            | Uso                                    | Alcance (scopes) |
|----------------------------|----------------------------------------|------------------|
| `authorization_code`       | Usuario interactivo (consentimiento)   | `read`           |
| `client_credentials`       | Servicio a servicio (backend)          | `read`           |

- **Solo lectura**: la aplicación nunca escribe, modifica ni publica en Mercado Libre.
- Tokens de acceso y refresh se almacenan **localmente en el servidor** (archivo `.env` o base de datos SQLite con permisos `600`), sin exposición al navegador ni a terceros.
- Renovación automática de tokens antes de su expiración; revocación inmediata al detectar error `401/403`.

---

## 📡 Endpoints oficiales consumidos

| Endpoint                              | Descripción                                                    | Parámetros clave                        |
|---------------------------------------|----------------------------------------------------------------|-----------------------------------------|
| `GET /sites/MCO/search`               | Búsqueda de publicaciones activas en Colombia                  | `q`, `category`, `limit`, `offset`, `sort` |
| `GET /items/{item_id}`                | Detalle completo de una publicación (precio, stock, atributos) | `attributes`, `include_attributes=all` |
| `GET /trends/MCO/{category_id}`       | Tendencias de búsqueda y demanda por categoría                 | `date_from`, `date_to`                  |
| `GET /categories/{category_id}`       | Metadatos de categoría (nombre, path, atributos)               | —                                       |
| `GET /users/{user_id}`                | Información pública del vendedor (reputación, ubicación)       | —                                       |

Todos los requests incluyen `Authorization: Bearer <access_token>` y respetan `X-RateLimit-*` headers.

---

## 🏗️ Arquitectura del flujo OAuth 2.0

```
┌─────────────┐     1. Redirect usuario a               ┌──────────────────┐
│  Navegador  │ ──────────────────────────────────────► │  auth.mercadolib │
│  (Usuario)  │     https://auth.mercadolibre.com/      │  .com.ar         │
└─────────────┘     authorization_code                  └────────┬─────────┘
                                                                  │
                                 2. Callback con `code`          │
                                                                  ▼
┌─────────────┐     3. POST /oauth/token                        ┌──────────────────┐
│  Backend    │ ◄────────────────────────────────────────────── │  api.mercadolib  │
│  (Servidor) │     code + client_id + client_secret            │  .com            │
└─────────────┘                                                └──────────────────┘
        │                                                               │
        │ 4. access_token + refresh_token (guardado seguro local)       │
        ▼                                                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        CONSULTAS DE SOLO LECTURA                            │
│  GET /sites/MCO/search?q=...&limit=50                                       │
│  GET /items/MLA123456?attributes=price,available_quantity,seller_id         │
│  GET /trends/MCO/MLA1000?date_from=2024-01-01                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Flujo `client_credentials`** (backend sin interacción de usuario):
```
POST /oauth/token
  grant_type=client_credentials
  client_id=...
  client_secret=...
→ access_token (válido ~6h, renovable)
```

---

## 📊 Casos de uso internos

1. **Rangos de precios por categoría**
   - Consulta `/sites/MCO/search?category=MLA1055&sort=price_asc&limit=50`
   - Agrega percentiles P10, P50, P90 para definir precio de entrada/venta.

2. **Tendencias de demanda**
   - Consulta `/trends/MCO/{category_id}` semanal/mensual.
   - Detecta categorías en crecimiento o estacionales.

3. **Disponibilidad y stock real**
   - `/items/{id}` → `available_quantity`, `status`, `seller_id`.
   - Filtra vendedores con reputación `green` y stock > umbral.

4. **Benchmark competitivo**
   - Compara precios de mismas palabras clave entre vendedores.
   - Identifica gaps de precio sin scraping ni bots.

---

## 🛡️ Política de privacidad y seguridad

| Principio                        | Implementación                                              |
|----------------------------------|-------------------------------------------------------------|
| **Solo lectura**                 | Scopes `read` únicamente; endpoints mutantes bloqueados en código. |
| **Sin datos personales**         | No se almacenan `buyer_id`, emails, teléfonos, direcciones de compradores. |
| **Credenciales locales**         | `client_id` / `client_secret` / `refresh_token` en `.env` (gitignored) o SQLite con permisos `600`. |
| **Sin persistencia de terceros** | Resultados de API se procesan en memoria; solo se guardan agregados anónimos (precio medio, stock medio). |
| **Revocación controlada**        | Botón "Revocar acceso" en UI admin → `POST /oauth/revoke` + borrado local. |
| **Auditoría**                    | Log de requests (endpoint, timestamp, status) sin payloads sensibles. |
| **Cumplimiento ML DevCenter**    | Respeta `X-RateLimit-*`, `Retry-After`, `User-Agent` identificativo. |

---

## 🚀 Despliegue (resumen)

```bash
# 1. Clonar solo la documentación (este repo)
git clone https://github.com/<tu-usuario>/radar-hexagonal-docs.git

# 2. Configurar variables de entorno (NO committear)
cp .env.example .env
# Editar .env con tus credenciales de Mercado Libre

# 3. Levantar servicio (Docker Compose / systemd / bare metal)
docker compose up -d   # o el método que uses

# 4. Autorizar OAuth (una vez)
# Abrir http://localhost:8095/auth/mercadolibre
# Conceder permisos → tokens se guardan localmente

# 5. Consultar endpoints internos
curl -H "Authorization: Bearer <token_interno>" http://localhost:8095/api/search?q=zapatillas&limit=20
```

> **Nota**: El código fuente de la herramienta es **privado** y no forma parte de este repositorio. Este repo contiene **solo la documentación pública** requerida para la aprobación en Mercado Libre DevCenter.

---

## 📄 Licencia y uso

- **Documentación**: MIT — libre para leer, copiar y adaptar.
- **Herramienta (R-HEXAGONAL)**: Propietaria, uso interno exclusivo.
- **Datos de Mercado Libre**: Sujetos a [Términos de uso de la API](https://developers.mercadolibre.com.ar/es_ar/terminos-y-condiciones) y [Políticas de DevCenter](https://developers.mercadolibre.com.ar/es_ar/devcenter).

---

## 📞 Contacto

Para dudas sobre la integración con Mercado Libre API:
- Revisar [Guía oficial de autenticación](https://developers.mercadolibre.com.ar/es_ar/autenticacion-y-autorizacion)
- Consultar [Referencia de endpoints](https://developers.mercadolibre.com.ar/es_ar/api-docs-2)

---

*Radar-Hexagonal (R-HEXAGONAL) — Inteligencia comercial privada sobre datos públicos de Mercado Libre Colombia (MCO).*