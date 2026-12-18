# NetworkTool

Programa de escritorio para trabajar con redes: encontrá los equipos conectados, cambiá la
IP de tu PC en un clic y abrí SSH, SFTP, Telnet o FTP en pestañas, sin otra herramienta.

Funciona en Windows 7 a 11 y en Linux. En español e inglés, con tema oscuro o claro.

[Instalar](#instalar) · [Usar](#usar) · [Privacidad](#seguridad-y-privacidad) ·
[Para programadores](#para-programadores) · [Cambios por versión](CHANGELOG.md)

## Instalar

Bajá el archivo para tu sistema desde [Releases](../../releases):

| Tu sistema | Archivo |
|---|---|
| Windows 10/11 de 64 bits (casi todas las PCs) | `win-x64` |
| Windows 7 u 8 de 64 bits | `win7-x64` |
| Cualquier Windows de 32 bits (7 a 11) | `win7-x86` |
| Linux de 64 bits (distros de 2022 en adelante) | `linux-x86_64.AppImage` |

En Windows hay dos formas, hacen lo mismo:

- **`portable.zip`**: descomprimí y abrí `NetworkTool.exe`. No instala nada.
- **`setup.exe`**: instalador con acceso directo y desinstalador.

En Linux: `chmod +x` al archivo y doble clic.

**Si Windows avisa "editor desconocido"**: es porque el programa no está firmado. Elegí
**Más información → Ejecutar de todas formas**. Para comprobar que el archivo es el original,
compará su código con el de `SHA256SUMS.txt`:

```
certutil -hashfile NetworkTool-7.4.0-win-x64-portable.zip SHA256
```

**Permisos**: abre como usuario normal. Solo pide Administrador para cambiar la IP. En Linux
eso usa `nmcli` (NetworkManager).

**En las versiones `win7`** no están la terminal local ni WSL (Windows 7 no lo permite). El
resto funciona igual.

## Usar

Dejá el mouse sobre cualquier control: aparece qué hace y su atajo.

| Quiero… | Dónde |
|---|---|
| Ver qué equipos hay en la red | [Escáner](#escáner-de-red) |
| Cambiar la IP de mi PC | [Tarjeta **Red**](#cambiar-la-ip) |
| Conectarme a un equipo | [Panel **Sesiones**](#sesiones-remotas) |
| Subir, bajar o editar archivos de un equipo | [Explorador](#explorador-de-archivos) |
| Ping, traceroute, Wake-on-LAN, DNS, subredes | Menú **Herramientas** |
| Cambiar tema, idioma o puertos a analizar | **Archivo → Configuración** |

### Escáner de red

1. Elegí el **adaptador**. La red y el rango se completan solos; los podés cambiar.
2. Tocá **Iniciar escaneo**. Cada equipo muestra IP, MAC, fabricante, nombre, puertos y tipo.
3. En la columna **Conectar** hay un botón por cada servicio encontrado (SSH, web, RDP…).
   Con clic derecho hay más: volver a escanear, poner un alias, guardar como sesión.

- **Monitor** repite el escaneo y avisa si aparece o se cae un equipo.
- **Exportar** guarda en CSV, Excel o PDF. **Inventario** guarda los equipos con su historial.
- Los puertos, los equipos en paralelo y los tiempos se eligen en **Configuración → Escaneo**.

### Cambiar la IP

En la tarjeta **Red** podés poner DHCP, IP manual o IPs secundarias, y guardar tus
configuraciones como **Perfiles**. **Config. anterior** vuelve a la última. Si un cambio
falla, se deshace solo.

### Sesiones remotas

1. Tocá **Nueva sesión** y completá protocolo, equipo, puerto y usuario.
2. Doble clic en el panel izquierdo para abrirla.
3. La primera vez pide usuario y contraseña. Si conecta, se guardan cifrados y la próxima
   vez se completan solos.

- **Conexión rápida**: escribí `usuario@equipo:puerto` o `ssh://equipo` y Enter.
- **SSH** trae el explorador de archivos al lado: podés usar los dos a la vez.
- **En esta PC** tiene PowerShell, CMD, Git Bash y tus distribuciones WSL.
- **MultiExec**: lo que escribís en una terminal se repite en todas las que lo tengan activo.
- SSH, SFTP, Telnet y FTP abren en pestañas. RDP, VNC y web abren con el programa del sistema.
- Las contraseñas se administran en **Archivo → Credenciales guardadas**. Ahí elegís si
  guardar siempre, preguntar o nunca.

### Explorador de archivos

- Doble clic entra a una carpeta y `..` sube un nivel. También podés pegar una ruta.
- Arrastrá archivos desde tu PC para subirlos.
- Clic derecho: descargar, abrir, abrir con…, editar, renombrar, permisos, copiar ruta,
  nueva carpeta y eliminar.
- **Abrir** usa el programa de tu PC. Cuando guardás, el cambio se sube solo.

### Atajos

| Acción | Atajo | Acción | Atajo |
|---|---|---|---|
| Iniciar escaneo | Ctrl+E | Panel de sesiones | F9 |
| Nueva sesión | Ctrl+N | Registro de actividad | Ctrl+L |
| Terminal local | Ctrl+Shift+T | Inventario | Ctrl+I |
| Credenciales guardadas | Ctrl+K | Acerca de | F1 |
| Configuración | Ctrl+, | Salir | Ctrl+Q |

## Seguridad y privacidad

- **Tus datos quedan en tu PC**: en `%APPDATA%\NetworkTool` (Windows) o
  `~/.config/networktool` (Linux). Para desinstalar sin dejar rastros, borrá esa carpeta.
- **Las contraseñas se guardan cifradas**, nunca en texto plano ni en el registro.
- **Solo sale a internet** para bajar la lista de fabricantes (Wireshark / IEEE) y, si una MAC
  no está en esa lista, para consultarla en api.macvendors.com.
- **No compartas nunca** esa carpeta de datos: tiene tus sesiones, equipos y credenciales.

Más detalle y cómo avisar de una falla: [SECURITY.md](SECURITY.md).

## Para programadores

Hace falta Python 3.9 o más nuevo (3.8 solo para la línea de Windows 7). Lo ideal es un
entorno virtual:

```bash
python -m venv .venv
.venv\Scripts\activate            # en Linux: source .venv/bin/activate
pip install -r requirements-dev.txt
```

| Para | Comando |
|---|---|
| Abrir la app | `python src/main.py` (con `--debug`, registro detallado) |
| Probar | `python -m unittest discover -s tests` |
| Probar la interfaz sin abrir ventanas | `python tests/smoke_ui.py` |
| Autodiagnóstico | `python src/main.py --selftest informe.json` |
| Armar los ejecutables de Windows | `python scripts/build_windows.py` |
| Armar el AppImage, en Linux | `python scripts/build_linux.py` |

### Qué hay en cada carpeta

```
src/            el código: main.py abre la app y networktool/ tiene todo lo demás
tests/          pruebas automáticas (no tocan tu red ni tu IP)
scripts/        arman los ejecutables, el instalador y el AppImage
assets/         ícono de la app
licenses/       bibliotecas de terceros y sus licencias
.github/        pruebas y publicación automáticas en GitHub
VERSION         la versión; es el único lugar donde se cambia
CHANGELOG.md    qué cambió en cada versión
```

No se suben a git (están en `.gitignore`): `dist/` porque se genera sola, `.venv/` porque se
instala, y cualquier archivo con datos de uso, claves o registros porque es privado.

### Ejecutables

Se arman con Nuitka y quedan en `dist/ejecutables_vX.Y.Z/`, junto a `SHA256SUMS.txt`. El
Python que uses define cuál sale: 3.12 con PySide6 arma `win-x64`; 3.8 con PySide2 arma
`win7-x64` o `win7-x86`. Para armarlos en tu PC hace falta además `pip install nuitka` e
Inno Setup 6 (o `--no-installer`). Normalmente los arma GitHub.

### Publicar una versión

1. Cambiá el número en `VERSION`.
2. En `CHANGELOG.md`, pasá lo de "Sin publicar" a la versión nueva, con la fecha.
3. Hacé el commit y subilo. Esperá a que las pruebas de GitHub queden en verde.
4. Subí la etiqueta: `git tag vX.Y.Z` y `git push origin vX.Y.Z`.
5. GitHub arma todos los ejecutables, prueba cada uno y crea la release.

Para ensayar sin publicar: `gh workflow run release.yml`.

## Colaborar

Problemas e ideas: abrí un *issue*. Para cambiar código: [CONTRIBUTING.md](CONTRIBUTING.md).

## Licencia

[GPL-3.0](LICENSE) © EstebanKZL. Componentes de terceros: [licenses/](licenses/README.md).
