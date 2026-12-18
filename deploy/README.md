# Despliegue de OpenWA en Dokploy

Guía para desplegar OpenWA en un servidor con Dokploy. Aplica a la rama `main` de este repositorio.

## Arquitectura

Un solo contenedor sirve la API y el dashboard en el puerto `2785`. Por eso basta un único dominio.

| Pieza                 | Valor                                            |
| --------------------- | ------------------------------------------------ |
| Puerto del contenedor | `2785`                                           |
| Volumen persistente   | `openwa-data` montado en `/app/data`             |
| Memoria recomendada   | 2 GB                                             |
| Dominio               | Un solo host, por ejemplo `openwa.tudominio.com` |

## 1. DNS

Crea un registro **A** del subdominio que elijas apuntando a la IP pública del servidor. Espera a que se propague antes de pedir el certificado.

## 2. Servicio en Dokploy

1. **Create Service → Application**.
2. **Provider**: Git (GitHub).
3. **Repositorio**: `JosueML/OpenWA-Cuba`. **Rama**: `main`.
4. **Build Type**: Dockerfile. Ruta: `Dockerfile`.
5. No hace falta ningún build arg. Solo si el servidor no alcanza `apt.postgresql.org`, añade `INSTALL_PG_CLIENT=false`. En ese caso el contenedor no incluye `pg_dump` ni `psql`, y los backups de PostgreSQL desde el contenedor no estarán disponibles.

## 3. Variables de entorno

Usa el mismo host en las tres URL. No pongas hosts distintos para la API y el dashboard.

```
NODE_ENV=production
API_MASTER_KEY=<cadena aleatoria de 32+ caracteres>
API_KEY_PEPPER=<otra cadena aleatoria>
BASE_URL=https://openwa.tudominio.com
DASHBOARD_URL=https://openwa.tudominio.com
CORS_ORIGINS=https://openwa.tudominio.com
ENABLE_SWAGGER=false
AUTO_START_SESSIONS=true
```

Genera las cadenas aleatorias con:

```bash
openssl rand -hex 32
```

Con SQLite no hace falta nada más. Para PostgreSQL, añade `DATABASE_TYPE=postgres`, `DATABASE_HOST`, `DATABASE_NAME`, `DATABASE_USERNAME` y `DATABASE_PASSWORD`, con una contraseña real.

No subas estos valores al repositorio.

## 4. Volumen

- **Mount type**: Volume.
- **Name**: `openwa-data`.
- **Mount path**: `/app/data`.

Ahí están la base de datos SQLite, las sesiones de WhatsApp y los medios. Si se pierde, hay que volver a vincular todos los números.

## 5. Dominio

- **Host**: `openwa.tudominio.com`.
- **Container port**: `2785`.
- **HTTPS**: activado, con Let's Encrypt.

El certificado necesita que los puertos 80 y 443 del servidor sean accesibles desde internet.

## 6. Primer arranque

1. Pulsa **Deploy** y revisa los logs hasta que el arranque termine sin errores de seguridad de producción.
2. Abre `https://openwa.tudominio.com`.
3. Entra con la `API_MASTER_KEY`.
4. Vincula un número escaneando el QR desde el dashboard.

## Comprobaciones

```bash
curl -I https://openwa.tudominio.com/api
```

Debe responder `200` o `401`. Un `401` significa que la API responde y pide autenticación.

## Problemas frecuentes

- **502 en el dominio**: el servicio no llega al contenedor. Comprueba el puerto `2785` y que el servicio esté desplegado.
- **Certificado no emitido**: revisa el registro DNS y que los puertos 80 y 443 estén abiertos.
- **Error de seguridad al arrancar**: el mensaje indica qué variable es débil, vacía o de ejemplo.
- **Build falla al descargar paquetes**: el servidor no llega a algún host externo (Debian, npm, PostgreSQL). Prueba la conectividad desde el servidor antes de reintentar.

## Actualizar

Cada cambio en `main` se despliega con **Deploy** en Dokploy. El build se hace en el servidor desde el código de `main`.

Antes de actualizar, haz backup del volumen `openwa-data`.

## Backup

Copia el contenido del volumen `openwa-data` fuera del servidor con regularidad. Para PostgreSQL, usa las herramientas del runbook de `docs/11-operational-runbooks.md`.
