# Guardtire – Portal de Garantías

Aplicación web para emitir garantías, calcular kilogramos de polímero y gestionar
usuarios de Guardtire AntiPinchazos.

> Esta guía está escrita para que **alguien sin conocimientos de programación**
> pueda volver a poner la app en línea en menos de 30 minutos. Sigue los pasos
> tal cual. Si algo se ve distinto a lo descrito, busca el botón equivalente.

---

## 🚀 Dónde vive la app

| Pieza | Servicio |
|-------|----------|
| Aplicación (Flask) | **Vercel** — se despliega sola con cada push a `master` |
| Base de datos (Postgres) | **Supabase** |
| Correos | **Resend** (dominio `guardtire.com` verificado) |
| Dominio | `dashboard.guardtire.com` (CNAME hacia Vercel) |

Los PDF no se guardan: se generan al momento con los datos de la base.

### Montarla desde cero

1. **Supabase** → New project, región *East US (North Virginia)*.
   En **Connect → Transaction pooler** copia la cadena (puerto **6543**) y
   reemplaza `[YOUR-PASSWORD]` por la contraseña de la base.
2. **Vercel** → Add New → Project → importa este repositorio y, **antes** de
   desplegar, agrega las variables de la tabla del final de esta guía.
3. Despliega, entra con `admin` y la clave que pusiste en `ADMIN_PASSWORD`.
4. Si tienes un respaldo `.json`: ⚙️ Usuarios → **📤 Restaurar copia**.
   Desde ese momento valen los usuarios y claves del respaldo.
5. Vercel → Settings → Domains → agrega `dashboard.guardtire.com` y crea en el
   DNS el CNAME que Vercel indique.

---

## 💾 Cómo respaldar los datos (hazlo cada semana)

La app tiene una función de **copia de seguridad completa con un solo clic**.

### Descargar la copia (lo más importante)

1. Entra como **admin**.
2. Ve a la pestaña **⚙️ Usuarios**.
3. En la tarjeta **💾 Copia de Seguridad**, clic en **📥 Descargar copia de seguridad**.
4. Se descarga un archivo `guardtire_backup_AAAAMMDD.json` con TODO:
   usuarios (con sus contraseñas), garantías y plantilla de correo.
5. Guarda ese archivo en Google Drive / Dropbox / disco externo.
   **Recomendado: una vez por semana.**

### Restaurar la copia (si algo se pierde o cambias de proveedor)

1. Entra como **admin** en la app (nueva o recuperada).
2. Pestaña **⚙️ Usuarios** → tarjeta **💾 Copia de Seguridad**.
3. Clic en **📤 Restaurar copia** → selecciona el archivo `.json` que guardaste.
4. Confirma el aviso.
5. La app te redirige al login. Inicia sesión con las credenciales del backup.

> ⚠ Restaurar **reemplaza todos los datos actuales** por los del archivo.
> Útil para mover la app a otro proveedor sin perder nada.

### Backup adicional en Excel

Si quieres un respaldo legible en hoja de cálculo:
**📋 Historial** → **⬇ Descargar Excel** (admin).

---

## 🛠️ Problemas comunes

**Error 500 o la app no abre**
→ Vercel → proyecto → **Logs**. Si falta una variable, el mensaje dice cuál.
Si la base no responde, revisa en Supabase que el proyecto no esté **pausado**.

**Los correos no se envían**
→ Verifica `RESEND_API_KEY` y que `guardtire.com` siga verificado en Resend.

**Cambié una variable y sigue igual**
→ En Vercel las variables solo se aplican al volver a desplegar:
Deployments → ⋯ → **Redeploy**.

---

## ⚙️ Configuración técnica (referencia rápida)

Variables de entorno reconocidas por la app:

| Variable | Para qué sirve |
|----------|----------------|
| `DATABASE_URL` | Cadena *Transaction pooler* de Supabase (puerto 6543). Sin ella usa SQLite, solo para desarrollo local |
| `SECRET_KEY` | Firma las sesiones. Cadena larga y aleatoria; obligatoria si hay `DATABASE_URL` |
| `RESEND_API_KEY` | Envío de correos |
| `ADMIN_PASSWORD` | Clave del primer `admin` (mínimo 10 caracteres). Solo se usa con la base vacía; después se puede borrar |

Estructura del proyecto:

```
garantias/
├── app.py              # Backend Flask completo
├── requirements.txt    # Dependencias Python
├── vercel.json         # Configuración de Vercel
├── Dockerfile          # Alternativa: correrla en un servidor con Docker
├── README.md           # Este archivo
├── templates/
│   ├── login.html      # Pantalla de login
│   └── dashboard.html  # Aplicación principal
└── static/
    └── logo.png        # Logo en el PDF
```

Ejecutar localmente (necesitas Python 3.12):

```bash
pip install -r requirements.txt
ADMIN_PASSWORD=una-clave-local python app.py
# Abrir http://localhost:5000
```

Roles de usuario:

| Rol | Qué puede hacer |
|-----|----------------|
| **admin** | Todo: calculadora, garantías, historial completo (editar/eliminar/exportar Excel), gestión de usuarios, plantilla de correo |
| **operario** | Calculadora, crear garantías, ver historial, descargar PDFs, reenviar correos |
