# mcp-correo-corporativo

Servidor MCP local para leer el correo corporativo por IMAP y escribir correos mediante borradores.
Corre en tu máquina y lo arranca el propio asistente de terminal (Claude Code o Codex) cuando lo
necesita.

## Herramientas

| Herramienta | Qué hace |
|---|---|
| `listar_carpetas` | Lista las carpetas del buzón |
| `buscar_correos` | Busca por texto, remitente, asunto, fechas o no leídos |
| `leer_correo` | Lee un correo completo sin marcarlo como leído |
| `descargar_adjunto` | Guarda un adjunto en `ATTACH_DIR` (por defecto, `correo-corporativo` dentro de la carpeta de descargas) |
| `crear_borrador` | Guarda un correo (o una respuesta) en Borradores, **sin enviarlo** |
| `listar_borradores` | Lista los borradores |
| `enviar_borrador` | Envía un borrador. Exige que para, cc, cco, asunto y cuerpo coincidan con el borrador |

## Instalación con tu asistente (la más fácil)

Necesitas tener instalado [Claude Code](https://claude.com/claude-code) o
[Codex](https://github.com/openai/codex). Ábrelo y pega esto:

```text
Instala el servidor MCP de https://github.com/samsalfer/mcp-correo-corporativo siguiendo la sección
"Instrucciones de instalación para agentes" de su README. No me pidas la contraseña por el chat.
```

El asistente lo descarga, lo configura y te pedirá que escribas tú la contraseña en el fichero `.env`.
Funciona en Linux, macOS y Windows.

## Instalación manual

No hace falta instalar Python: [uv](https://docs.astral.sh/uv/) descarga la versión adecuada.

**Linux y macOS**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh     # en macOS también: brew install uv
git clone https://github.com/samsalfer/mcp-correo-corporativo.git
cd mcp-correo-corporativo
cp .env.example .env && chmod 600 .env              # rellena servidores, usuario y contraseña
uv run server.py --probar
```

**Windows (PowerShell)**

```powershell
winget install --id=astral-sh.uv -e
git clone https://github.com/samsalfer/mcp-correo-corporativo.git    # o descarga el ZIP desde GitHub
cd mcp-correo-corporativo
copy .env.example .env                                         # rellénalo con el Bloc de notas
uv run server.py --probar
```

En Windows no existe `chmod`; el `.env` queda protegido por estar dentro de tu carpeta de usuario.

**Registrarlo en tu asistente** (desde la carpeta del proyecto):

| Asistente | Comando | Comprobar |
|---|---|---|
| Claude Code | `claude mcp add correo-corporativo -s user -- uv run --directory "$PWD" server.py` | `/mcp` dentro de Claude Code |
| Codex | `codex mcp add correo-corporativo -- uv run --directory "$PWD" server.py` | `codex mcp list` |

En Codex, añade además esto a `~/.codex/config.toml` para que pida siempre confirmación antes de
enviar (ver [Confirmación antes de enviar](#confirmación-antes-de-enviar)):

```toml
[mcp_servers.correo-corporativo.tools.enviar_borrador]
approval_mode = "prompt"
```

Después reinicia el asistente.

## Instrucciones de instalación para agentes

Si eres un agente instalando este servidor para el usuario, sigue estos pasos en orden:

1. Detecta el sistema operativo. Comprueba si `uv` está instalado (`uv --version`); si no, instálalo
   con el método oficial (`curl -LsSf https://astral.sh/uv/install.sh | sh` en Linux/macOS,
   `winget install --id=astral-sh.uv -e` en Windows) y comprueba que funciona.
2. Pregunta al usuario dónde quiere el proyecto (por defecto, `mcp-correo-corporativo` en su carpeta de
   usuario) y clona el repositorio allí.
3. Copia `.env.example` a `.env`. En Linux y macOS ejecuta `chmod 600 .env`.
4. Pregunta al usuario los servidores IMAP y SMTP de su correo (si no los sabe: están en la
   configuración de la cuenta de su programa de correo, o se los da su departamento de informática),
   su usuario de correo, su dirección y el nombre que quiere que vean los destinatarios. Rellena
   `IMAP_HOST`, `IMAP_PORT`, `SMTP_HOST`, `SMTP_PORT`, `MAIL_USER`, `MAIL_FROM` y `MAIL_NAME`.
   No inventes los servidores: si el usuario no los sabe, para y díselo.
5. **No pidas, no escribas y no leas la contraseña.** Dile al usuario que abra `.env` con su editor,
   ponga la contraseña en `MAIL_PASS` y guarde. Espera a que confirme. A partir de ahí no vuelvas a
   leer el `.env`.
6. Ejecuta `uv run server.py --probar` dentro de la carpeta del proyecto. Si falla, enseña el error y
   ayuda a resolverlo (usuario o contraseña incorrectos, red, etc.).
7. Registra el servidor en el asistente en el que estás, con la ruta absoluta de la carpeta:
   - Claude Code: `claude mcp add correo-corporativo -s user -- uv run --directory "<ruta absoluta>" server.py`
   - Codex: `codex mcp add correo-corporativo -- uv run --directory "<ruta absoluta>" server.py`, y añade a
     `~/.codex/config.toml` la sección `[mcp_servers.correo-corporativo.tools.enviar_borrador]` con
     `approval_mode = "prompt"` (sin tocar el resto del fichero).
8. Dile al usuario que reinicie el asistente y explícale que, antes de enviar cada correo, verá un
   aviso con todo su contenido, y que nunca debe aprobar `enviar_borrador` de forma automática.

## Confirmación antes de enviar

El envío está pensado en dos pasos: primero `crear_borrador` y, después, `enviar_borrador` cuando lo
confirmes. `enviar_borrador` recibe los destinatarios (para, cc y cco), el asunto y el cuerpo, y solo
envía si coinciden con el borrador guardado. Así el aviso de permiso del asistente te enseña
exactamente lo que va a salir, incluidas las copias ocultas.

Esto protege frente a la inyección de instrucciones: un correo malicioso que lea el agente puede
intentar que envíe información a un tercero (por ejemplo, poniéndolo en CCO). Revisa el aviso
antes de aceptarlo.

Ese aviso es la confirmación, así que no lo desactives:

- **Claude Code:** no añadas `mcp__correo-corporativo__enviar_borrador` a la lista de permisos permitidos.
- **Codex:** ya pide aprobación por defecto; `approval_mode = "prompt"` (ver la instalación) lo
  asegura aunque cambies la configuración general. No uses `--dangerously-bypass-approvals-and-sandbox`
  con este servidor.

Las herramientas de lectura sí se pueden permitir sin problema.

## Notas

- El contenido de los correos que lea el agente se envía al modelo que uses.
- La contraseña vive solo en `.env`, que está fuera de git.
- Las conexiones IMAP y SMTP verifican el certificado TLS del servidor.
- Los adjuntos se guardan con permisos `600` (y la carpeta, si la crea el servidor, con `700`).
