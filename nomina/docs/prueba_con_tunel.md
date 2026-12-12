# Que otra persona pruebe el sistema desde su computadora (túnel de Cloudflare)

Su computadora hace de servidor y Cloudflare le da una dirección `https://…trycloudflare.com` a la que se
entra desde cualquier lugar. **La otra persona no instala nada en su computadora**: sólo usa el navegador y una
aplicación de verificación en el teléfono.

Sólo para pruebas con datos ficticios: la dirección cambia cada vez que abre el túnel y esta instalación no
tiene respaldos.

## Parte A — Instalar el sistema en su computadora (una sola vez)

Siga los pasos 1 a 4 de [instalacion_local.md](instalacion_local.md) (Python, descargar, instalar, crear su
usuario y, si quiere, `cargar_demo`).

## Parte B — Preparar el túnel (una sola vez)

1. Instale `cloudflared`:
   - **Windows:** en la terminal: `winget install --id Cloudflare.cloudflared` (cierre y vuelva a abrir la
     terminal después).
   - **Mac:** `brew install cloudflared`
2. Abra el archivo `.env` de la carpeta `nomina` con el Bloc de notas (Windows) o TextEdit (Mac).
3. Cambie la línea que empieza con `DJANGO_ALLOWED_HOSTS=` por:
   ```
   DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,.trycloudflare.com
   ```
4. Añada al final:
   ```
   DJANGO_CSRF_TRUSTED_ORIGINS=https://*.trycloudflare.com
   NOMINA_PROXIES_CONFIABLES=1
   ```
5. Guarde el archivo.

## Parte C — Crear el usuario de la otra persona (una sola vez)

1. Arranque el sistema (Parte D, paso 1) y entre en <http://127.0.0.1:8000> con su usuario.
2. **Usuarios → Nuevo usuario**: nombre, rol (**Preparador** para que procese nóminas, **Solo lectura** para
   que sólo mire), compañía *Restaurante La Ceiba, LLC* y una contraseña temporal de 12 caracteres o más.

## Parte D — Cada vez que quiera que la persona entre

1. Terminal 1 (en la carpeta `nomina`):
   - Windows: `.venv\Scripts\activate` y luego `python manage.py runserver`
   - Mac: `source .venv/bin/activate` y luego `python manage.py runserver`
2. Terminal 2 (cualquier carpeta):
   ```
   cloudflared tunnel --url http://localhost:8000
   ```
   Espere a que aparezca un recuadro con una dirección como
   `https://palabras-al-azar.trycloudflare.com`.
3. Envíe esa dirección a la persona. La primera vez, envíele también el usuario y la contraseña temporal.
4. Deje las dos terminales abiertas y la computadora prendida (sin suspenderse) mientras la persona prueba.
5. Para terminar: **Ctrl + C** en las dos terminales. La dirección deja de funcionar.

## Lo que hace la otra persona

1. Instala en el **teléfono** Google Authenticator o Microsoft Authenticator.
2. Abre la dirección en el navegador y entra con el usuario y la contraseña temporal.
3. El sistema le pide cambiar la contraseña y escanear un código QR con la aplicación del teléfono.
4. Las próximas veces: usuario, contraseña y el código de 6 dígitos del teléfono.

## Si algo falla

| Problema | Solución |
|---|---|
| `winget` no se reconoce | Descargue `cloudflared` de <https://github.com/cloudflare/cloudflared/releases> (archivo `cloudflared-windows-amd64.msi`) |
| La página dice *Bad Request (400)* | Revise la línea `DJANGO_ALLOWED_HOSTS` del `.env` y reinicie la terminal 1 |
| *Forbidden (403) CSRF* al entrar | Revise la línea `DJANGO_CSRF_TRUSTED_ORIGINS` del `.env` y reinicie la terminal 1 |
| La dirección no abre | ¿Siguen abiertas las dos terminales? Si reabrió el túnel, la dirección cambió: envíe la nueva |
| La persona quedó bloqueada (5 intentos) | Usted: **Usuarios → Desbloquear**, o `python manage.py axes_reset` |
| El código de 6 dígitos no funciona | La hora del teléfono debe estar en automático |

Lo que hace cada persona queda en **Auditoría** con su nombre. Al terminar la fase de prueba, desactive el
usuario en **Usuarios**.
