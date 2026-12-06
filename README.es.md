<img src="assets/banner.svg" width="100%" alt="CloudLockFixer Banner">

# CloudLockFixer (CLF-WDAS)

[![CI](https://img.shields.io/github/actions/workflow/status/file-bricks/CloudLockFixer/tests.yml?branch=main&label=CI)](https://github.com/file-bricks/CloudLockFixer/actions)
[![Estado de Pytest](https://img.shields.io/badge/tests-451%20recopiladas-blue)](https://github.com/file-bricks/CloudLockFixer)
[![Versión de Python](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13-blue)](https://www.python.org/)
[![Plataforma](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-blue)](https://github.com/file-bricks/CloudLockFixer)
[![Privacidad](https://img.shields.io/badge/privacy-100%25%20Local--First%20%7C%20Zero--Egress-brightgreen)](SECURITY.md)
[![Política de Seguridad](https://img.shields.io/badge/security-Policy%20%7C%20SHA--256%20Verificado-blue)](SECURITY.md)
[![Licencia](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Atribución](https://img.shields.io/badge/Attribution-NOTICE-blue)](NOTICE)
[![Contribuir](https://img.shields.io/badge/Contribuir-Gu%C3%ADa-blue)](CONTRIBUTING.md#english)
[![Verificado](https://img.shields.io/badge/Verificado-2026--10--11-blue)](https://github.com/file-bricks/CloudLockFixer)
[![Ecosistema](https://img.shields.io/badge/ecosystem-file--bricks-blue)](https://github.com/file-bricks)
[![Umbrella](https://img.shields.io/badge/umbrella-open--bricks-blue)](https://github.com/open-bricks)
[![Versión](https://img.shields.io/badge/version-0.2.3-blue)](pyproject.toml)
[![Preparado para LLM](https://img.shields.io/badge/LLM--Ready-llms.txt-blue)](llms.txt)

> 🌐 **Idiomas:** [English](README.md) | [Deutsch](README.de.md) | [Español](README.es.md)

> [!NOTE]
> **Integración con IA / LLM:** Este repositorio incluye un archivo [`llms.txt`](llms.txt) que proporciona directrices de arquitectura legibles por máquina, interfaces de línea de comandos (CLI) y contratos de seguridad para asistentes de código basados en IA.

**CloudLockFixer** *con servicio de acciones diferidas (CLF-WDAS)* es una herramienta para la bandeja del sistema (system tray) y CLI en Windows que ejecuta operaciones de archivos y carpetas (**renombrar / mover / eliminar**) de forma fiable en carpetas sincronizadas en la nube, incluso cuando el filtro de archivos en la nube de Windows (`cldflt`) las bloquea. Simplemente **pones una acción en cola** y se ejecuta **"eventualmente", de manera automática** — disparar y olvidar (*fire & forget*).

---

## Navegación rápida

- [Resumen](#cloudlockfixer-clf-wdas)
- [Capacidades clave e invariantes de gobernanza](#capacidades-clave-e-invariantes-de-gobernanza)
- [Arquitectura interactiva y ciclo de vida](#arquitectura-interactiva-y-ciclo-de-vida)
  - [Diagrama de flujo de arquitectura](#diagrama-de-flujo-de-arquitectura)
  - [Ciclo de vida de tareas y secuencia de reserva](#ciclo-de-vida-de-tareas-y-secuencia-de-reserva)
- [¿Por qué CloudLockFixer?](#por-qué)
- [Comienza aquí](#comienza-aquí)
- [Características](#características)
- [Proveedores de nube compatibles](#proveedores-de-nube-compatibles)
- [Instalación y guía rápida](#instalación)
- [Guía de uso](#uso)
  - [Aplicación en la bandeja del sistema](#aplicación-en-la-bandeja-del-sistema)
  - [CLI (para LLMs y scripts)](#cli-para-llms-y-scripts)
  - [Archivo de cola (`queue.txt`)](#queuetxt-humanollm)
- [Cómo funciona](#cómo-funciona)
  - [Cadenas de pasos múltiples](#cómo-funciona)
  - [Mecanismo de reserva criptográfico copy+delete](#cómo-funciona)
  - [Worker y protección de proveedores](#cómo-funciona)
- [Matriz del ecosistema hermano](#matriz-del-ecosistema-hermano)
- [Seguridad y privacidad](#seguridad-y-privacidad)
- [Contexto de descubrimiento](#contexto-de-descubrimiento)
- [Estado y hoja de ruta](#estado-y-hoja-de-ruta)
- [Licencia](#licencia)

---

## Capacidades clave e invariantes de gobernanza

| Invariante | Categoría | Comportamiento e implementación | Invariante de seguridad y gobernanza |
|---|---|---|---|
| INV-LOCAL-01 | Local-First y Zero-Egress | Ejecución 100% offline sin llamadas externas de red, analíticas, seguimiento ni telemetría. | **Aislamiento hermético:** Verificado mediante análisis estático AST (	est_offline_zero_egress_no_network_imports). |
| INV-RUNAS-02 | Modo de usuario no privilegiado | Se ejecuta íntegramente en el espacio de usuario no privilegiado (RunAsInvoker). | **Ámbito confinado:** Claves de registro y menús contextuales residen exclusivamente en HKCU sin avisos de UAC ni privilegios de administrador. |
| INV-HASH-03 | Copia y borrado criptográfico | Cuando cldflt.sys bloquea movimientos atómicos, CLF transmite contenido al destino y verifica hashes SHA-256 coincidentes. | **Cero pérdida de datos:** Los archivos de origen nunca se desenlazan hasta que el resumen del destino coincida bit a bit. |
| INV-CHAIN-04 | Cadenas atómicas de pasos múltiples | Admite secuencias ordenadas de 1 a 4 operaciones (
ename, move, delete separadas por &&). | **Seguridad condicional:** El paso $ se ejecuta estrictamente tras el éxito del paso -1$. Las operaciones destructivas se cancelan si fallan los pasos anteriores. |
| INV-SENSOR-05 | Sensor de proveedores multicloud | Inspecciona y detecta automáticamente 8 motores de sincronización: OneDrive, Dropbox, Google Drive, Box, iCloud, Nextcloud, pCloud y Synology Drive. | **Pausa selectiva:** Solo los motores de sincronización respaldados por carpetas se pausan temporalmente durante bloqueos persistentes; los montajes virtuales nunca se pausan. |
| INV-IDEMP-06 | Reintento determinista e idempotente | Las tareas realizan transiciones entre pending, done,
etryable, locked y
ailed_permanent. | **Resiliencia de estado:** Los orígenes faltantes sin destinos se bloquean de forma segura; las tareas ya completadas siguen siendo éxitos idempotentes. |
| INV-TRIM-07 | Tratamiento defensivo de origen y solo lectura | Los atributos de solo lectura se retiran defensivamente antes del borrado; los cambios de solo mayúsculas/minúsculas se gestionan con seguridad. | **Limpieza del sistema de archivos:** Protege contra restos bloqueados de solo lectura y estados intermedios corruptos. |
| INV-PLAT-08 | Fundación multiplataforma | Lógica central y de directorio de datos multiplataforma compatible con Windows, Linux (autostart XDG) y macOS (LaunchAgents). | **Paridad de plataforma:** La cola central y el worker se ejecutan limpiamente en los principales sistemas operativos de escritorio. |
| INV-DOCS-09 | Documentación simétrica y trilingüe | Paridad de documentación en inglés (README.md), alemán (README.de.md) y español (README.es.md) respaldada por llms.txt. | **Transparencia arquitectónica:** Directrices operativas completas accesibles tanto para desarrolladores humanos como para agentes de codificación autónomos. |
| INV-SLA-10 | Gobernanza de código abierto y SLA | Licencia MIT, rastreador público de problemas en GitHub y SLA de seguridad comprometido. | **Compromiso de seguridad:** SLA de respuesta inicial de 48 horas y compromiso de triaje de 5 días hábiles documentados en SECURITY.md. |

---

## Arquitectura interactiva y ciclo de vida

### Diagrama de flujo de arquitectura

```mermaid
flowchart TD
    subgraph Inputs["1. Canales de entrada"]
        CLI["Comando CLI<br/><code>clf add --chain ...</code>"]
        TRAY["Bandeja PySide6<br/><code>Diálogo de tareas</code>"]
        QTXT["Archivo de cola<br/><code>%LOCALAPPDATA%/.../queue.txt</code>"]
        CTX["Menú contextual Explorer<br/><code>Clic derecho HKCU</code>"]
    end

    subgraph Core["2. Orquestador de cola y estado"]
        PARSER["Analizador y normalizador de cola"]
        VAL["Validador de cadenas<br/>(1-4 pasos: rename / move / delete)"]
        STATE[("Almacén de estado local<br/><code>queue.json</code>")]
    end

    subgraph Sensor["3. Sensor de proveedores multicloud"]
        DETECT{"¿Cliente de sincronización activo?<br/>(OneDrive, Dropbox, Google Drive,<br/>Box, iCloud, Nextcloud, pCloud, Synology)"}
        PROV_PAUSE["Pausa selectiva del cliente<br/>(Solo montajes en carpeta)"]
    end

    subgraph Engine["4. Motor de ejecución resiliente"]
        DIRECT["Operación directa in situ<br/>(Atómico <code>os.replace</code>)"]
        CHECK_LOCK{"¿Bloqueo detectado?<br/>(<code>cldflt.sys</code> / WinError 5)"}
        COPY["Copia en flujo<br/>(Destino temporal)"]
        HASH["Verificación de resumen SHA-256<br/>(Comprobación bit a bit)"]
        DEL["Desenlace defensivo de origen<br/>(Quitar solo lectura y borrar)"]
        PROV_RESUME["Reanudar cliente de sincronización"]
    end

    subgraph Outcomes["5. Resultados deterministas"]
        SUCCESS["Marcar paso completado<br/>(Continuar al siguiente paso)"]
        RETRY["Cola de reintento duradera<br/>(Intervalo configurable)"]
        BLOCKED["Marcar bloqueado<br/>(Conflicto de destino / origen ausente)"]
    end

    CLI --> PARSER
    TRAY --> PARSER
    QTXT --> PARSER
    CTX --> PARSER

    PARSER --> VAL --> STATE
    STATE --> DETECT
    DETECT -- "Escalada de bloqueo requerida" --> PROV_PAUSE --> DIRECT
    DETECT -- "Intento estándar" --> DIRECT

    DIRECT -- "Éxito" --> SUCCESS
    DIRECT -- "Bloqueado / Denegado" --> CHECK_LOCK
    CHECK_LOCK -- "Sí" --> COPY --> HASH
    HASH -- "Hash verificado" --> DEL --> PROV_RESUME --> SUCCESS
    HASH -- "Discrepancia / Bloqueado" --> PROV_RESUME --> RETRY
    CHECK_LOCK -- "Conflicto terminal" --> PROV_RESUME --> BLOCKED
```

### Ciclo de vida de tareas y secuencia de reserva

```mermaid
sequenceDiagram
    autonumber
    actor User as Usuario / Agente
    participant Ingest as Entrada de cola (CLI / Bandeja / Archivo)
    participant Worker as Motor de trabajo (Worker)
    participant Sensor as Sensor de proveedores
    participant FS as Sistema de archivos local y controlador cldflt

    User->>Ingest: Enviar tarea (p. ej. cadena rename / move / delete)
    Ingest->>Worker: Guardar tarea pendiente en queue.json
    Worker->>FS: Intentar operación directa atómica (os.replace)

    alt Operación exitosa de inmediato
        FS-->>Worker: Archivo reemplazado con éxito
        Worker->>User: Paso completado (estado: done)
    else Bloqueo cldflt.sys / WinError 5 Acceso denegado
        FS-->>Worker: Error: Archivo bloqueado por el filtro Cloud Files
        Worker->>Sensor: Comprobar proveedor de sincronización responsable (OneDrive, Dropbox, etc.)
        opt Proveedor basado en carpeta con bloqueo persistente
            Sensor->>FS: Solicitar pausa temporal del cliente de sincronización
        end
        Worker->>FS: Paso de reserva 1: Transmitir copia hacia el destino
        Worker->>FS: Paso de reserva 2: Calcular resumen SHA-256 en origen y copia
        FS-->>Worker: Coincidencia SHA-256 verificada (100% integridad bit a bit)
        Worker->>FS: Paso de reserva 3: Desenlazar archivo de origen (retirar solo lectura defensivamente)
        opt El cliente de sincronización fue pausado
            Sensor->>FS: Reanudar proceso del cliente de sincronización
        end
        Worker->>User: Reserva exitosa (estado: done, sin pérdida de datos)
    else Conflicto de destino irrecuperable
        Worker->>User: Marcar tarea bloqueada (estado: blocked, conserva datos)
    end
```

### Topología Arquitectónica ASCII (Proyección en Cuatro Vistas)

```text
========================================================================================
             CloudLockFixer: Topología Arquitectónica en Cuatro Vistas
========================================================================================

[VISTA 1: TIEMPOS DE EJECUCIÓN, INTERACCIÓN DEL USUARIO Y CANALES DE ENTRADA]
  +----------------------------------------------------------------------------------+
  | Interfaces de Entrada, Integración de Escritorio y LLM                           |
  | - CLI Headless: 'clf add --chain "rename A->B && delete C" | run-now | list'     |
  | - Bandeja del Sistema PySide6: Demonio único, Diálogo de Tareas, Vista de Cola   |
  | - Menús Contextuales: Windows Explorer (HKCU), Linux (Nautilus/Dolphin), macOS   |
  | - Monitor de Archivo de Cola: %LOCALAPPDATA%/CloudLockFixer/queue.txt            |
  | - Protección contra Inyecciones: Aislamiento argv; modo usuario no privilegiado  |
  +----------------------------------------------------------------------------------+
                                           |
                                           | (ingesta -> parseo -> validación)
                                           v
[VISTA 2: MOTOR SOBERANO CLOUDLOCKFIXER Y ORQUESTADOR DE COLAS]
  +----------------------------------------------------------------------------------+
  | Despacho de Tareas, Sensor Cloud y Motor de Ejecución Resiliente                 |
  | - Cadenas Multietapa: 1-4 pasos atómicos (rename, move, delete) con parada segura|
  | - Sensor de Nube: 8 proveedores (OneDrive, Dropbox, Google Drive, Box, etc.)     |
  | - Protección de Montajes Virtuales: pausa selectiva de carpetas; unidades libres |
  | - Programador de Retroceso: retroceso exponencial configurable y demora          |
  | - Motor de Respaldo: copia en flujo + SHA-256 + eliminación segura de origen     |
  +----------------------------------------------------------------------------------+
                                           |
                                           | (transiciones de estado / persistencia)
                                           v
[VISTA 3: PERSISTENCIA EN TIEMPO DE EJECUCIÓN, REGISTROS Y NIVELES DE ALMACENAMIENTO]
  +----------------------------------------------------------------------------------+
  | Almacén Local de Estado e Integridad (%LOCALAPPDATA% / Dominio de Usuario)       |
  | - Almacén de Estado Duradero: %LOCALAPPDATA%/CloudLockFixer/queue.json           |
  | - Transiciones: pending -> retryable -> blocked -> failed_permanent -> done     |
  | - Verificación Criptográfica: Registro de coincidencia SHA-256 bit a bit        |
  | - Defensa Multi-Host: Filtros .gitignore para *-conflict-*, LOCK.*               |
  | - Registro Local: %LOCALAPPDATA%/CloudLockFixer/clf.log con rotación             |
  +----------------------------------------------------------------------------------+
                                           |
                                           | (perímetro de aislamiento air-gap)
                                           v
[VISTA 4: PERÍMETRO AIR-GAP, RUNASINVOKER Y LÍMITE ZERO-EGRESS]
  +----------------------------------------------------------------------------------+
  | Invariantes de Seguridad, Privacidad y Aislamiento                               |
  | - Modo No Privilegiado RunAsInvoker: ejecución en espacio de usuario (INV-PRIV-02|
  | - 100% Local-First y Zero Egress: 0 sockets de red, 0 HTTP, 0 telemetría remota  |
  | - Cumplimiento de Enlace Dinámico: PySide6 LGPL-3.0 Sección 4 bibliotecas compart|
  | - Aislamiento Zero-Copyleft: Núcleo permisivo 100% MIT                           |
  | - Invariantes SBOM Nivel 1: INV-LOCAL-01..INV-SLA-10 auditados                   |
  +----------------------------------------------------------------------------------+
========================================================================================
```

---

## ¿Por qué?

El controlador `cldflt.sys` (instalado por OneDrive, Dropbox, Google Drive, iCloud — cualquier servicio que use la API Cloud Files de Windows) intercepta las llamadas a `rename()` a nivel de controlador y devuelve "Acceso denegado" / `EXDEV` mientras está activo. La **solución recomendada por Microsoft** consiste en reemplazar `rename()` por **`copy()` + `delete()`** — que es exactamente lo que hace esta herramienta, añadiendo reintentos diferidos y pausa opcional del cliente de sincronización.

## Comienza aquí

| Necesidad | Punto de entrada |
|---|---|
| Resolver un bloqueo "Acceso denegado" de OneDrive o Cloud Files | Inicia la aplicación en la bandeja con `START.bat` y añade una tarea diferida |
| Automatizar operaciones bloqueadas desde scripts o agentes LLM | Utiliza `PYTHONPATH=src python -m cloudlockfixer.cli` |
| Inspeccionar el modelo de seguridad antes de borrar nada | Consulta [`docs/DESIGN.md`](docs/DESIGN.md) |
| Encolar trabajo sin abrir la interfaz gráfica | Edita `%LOCALAPPDATA%\CloudLockFixer\queue.txt` |
| Verificar el árbol de fuentes | Ejecuta `PYTHONPATH=src python -m pytest -q` |

## Características

- Pone operaciones de archivos/carpetas en cola y deja que se ejecuten (*fire & forget*).
- Mecanismo de reserva `copy+delete` que esquiva el bloqueo de `cldflt` de forma automática.
- Cadenas de 1 a 4 pasos con ordenación segura: los pasos destructivos solo se ejecutan tras el éxito del paso previo (cero pérdida de datos).
- Múltiples vías de entrada: **CLI** (para LLMs y scripts), **`queue.txt`** legible por humanos, **diálogo de bandeja** y menú contextual del **clic derecho en el Explorador**.
- Reintento automático en un intervalo configurable (por defecto 2 h) y bajo demanda.
- Pausa/reanudación opcional del cliente de sincronización durante una operación para proveedores basados en carpetas compatibles.
- Vigilante preventivo (*watcher*) opcional que pausa/reanuda el cliente de sincronización según la tasa de cambios de carpetas.
- Proveedores de Windows compatibles: OneDrive, Google Drive, Dropbox, Box, iCloud, Nextcloud, pCloud y Synology Drive.
- Inicio automático mediante el registro de Windows, entrada de escritorio XDG en Linux o plist de LaunchAgent en macOS; aplicación de instancia única en bandeja.

## Proveedores de nube compatibles

| Proveedor | Tipo | Mecanismo de detección | Soporte de Pausa/Reanudación |
|-----------|------|------------------------|------------------------------|
| **OneDrive** | Montaje en carpeta | Registro y entorno (`OneDriveConsumer` / `OneDriveCommercial`) | Sí (`OneDrive.exe`) |
| **Dropbox** | Montaje en carpeta | `%LOCALAPPDATA%\Dropbox\info.json` | Sí (`Dropbox.exe`) |
| **Google Drive** | Montaje virtual | Escaneo de letra de unidad montada y Registro | No (Protección segura de montajes virtuales) |
| **Box** | Montaje en carpeta | Registro `HKCU\Software\Box\Box` | Sí (`Box.exe`) |
| **iCloud** | Montaje en carpeta | Raíz predeterminada `%USERPROFILE%\iCloudDrive` | Sí (`iCloudDrive.exe`) |
| **Nextcloud** | Montaje en carpeta | Archivo de configuración `%APPDATA%\Nextcloud\nextcloud.cfg` | Sí (`nextcloud.exe`) |
| **pCloud** | Montaje virtual | Comprobación de etiqueta de volumen (`pCloud`) | No (Protección segura de montajes virtuales) |
| **Synology Drive** | Montaje en carpeta | Configuración `%LOCALAPPDATA%\SynologyDrive\data\session` | Sí (`SynologyDrive.exe`) |

## Instalación

### Requisitos
- Windows (el filtro `cldflt` es específico de Windows; el núcleo headless es compatible con Linux y macOS)
- Python 3.10+
- PySide6 (>= 6.7)

### Pasos
1. Clonar el repositorio
2. `pip install -r requirements.txt`
3. Iniciar la aplicación de bandeja: doble clic en `START.bat`, o
   `PYTHONPATH=src python -m cloudlockfixer`

## Guía de uso

### Muestra visual e interfaz

| Gestión de cola en la bandeja | Sensores multi-nube y estado de proveedores |
| :---: | :---: |
| [![Gestión de cola](screenshots/store/01_tray-queue-management.png)](screenshots/store/01_tray-queue-management.png) | [![Estado de proveedores](screenshots/store/02_multicloud-provider-support.png)](screenshots/store/02_multicloud-provider-support.png) |
| *Gestión intuitiva de cola de tareas con indicadores de estado en tiempo real, registro de acciones diferidas y control de reintentos.* | *Detección automática de 8 proveedores de nube con separación clara entre motores basados en carpetas y unidades virtuales.* |

| Vigilante preventivo y retroceso exponencial | Arquitectura multiplataforma y preparación para Store |
| :---: | :---: |
| [![Ajustes del vigilante preventivo](screenshots/store/03_preventive-watcher-settings.png)](screenshots/store/03_preventive-watcher-settings.png) | [![Arquitectura multiplataforma](screenshots/store/04_cross-platform-architecture.png)](screenshots/store/04_cross-platform-architecture.png) |
| *Ajuste preciso de intervalos de fondo (30 min a 12 h), multiplicadores de retroceso y umbrales de eventos del sistema de archivos.* | *Arquitectura hermética sin salidas de red (Zero-Egress), modo usuario sin privilegios (`RunAsInvoker`) y empaquetado nativo MSIX.* |

### Aplicación en la bandeja del sistema
Se inicia con Windows cuando el inicio automático está activado. Menú de la bandeja: *Añadir tarea…*, *Ejecutar ahora* (también *con pausa de OneDrive*), *Intervalo* (pasos de 30 min, por defecto 2 h), *Iniciar con Windows*, *Abrir carpeta de datos*. Esta opción abre la carpeta local de la aplicación con `queue.txt` y los archivos de registro. El diálogo para añadir tareas permite elegir si el origen es un archivo o una carpeta.

### CLI (para LLMs y scripts)
```bash
clf add --rename "C:\...\OldFolder" "NewName"
clf add --move   "C:\local\x"        "C:\onedrive\x"
clf add --delete "C:\onedrive\old"
clf add --chain  'move "C:\local\x" "C:\onedrive\x" && delete "C:\onedrive\old"'
clf list
clf retry <id>
clf retry-all
clf run-now [--pause]
```
(Invocación en desarrollo: `PYTHONPATH=src python -m cloudlockfixer.cli ...`)

### queue.txt (humano/LLM)
Un archivo en `%LOCALAPPDATA%\CloudLockFixer\queue.txt`, una línea por tarea (`rename` / `move` / `delete`, encadenamiento con `&&`). Las líneas procesadas se comentan automáticamente con `#>`.

## Cómo funciona

- **Cadenas (1–4 pasos):** El paso N se ejecuta solo tras el éxito del paso N-1. Un `delete` destructivo solo se ejecuta después de que el paso anterior finalizó con éxito → sin pérdida de datos.
- **Primitiva copy+delete:** Primero se intenta una operación directa; ante un bloqueo pasa automáticamente a copiar → verificar → eliminar. Idempotente (seguro para reintentos).
- **Worker:** Se ejecuta al iniciar + cada 2 h (configurable) + bajo demanda. Solo una tarea que falla repetidamente y aún es ejecutable puede pausar el cliente de sincronización responsable durante esa ejecución. Un origen faltante nunca activa la pausa del proveedor: un movimiento o borrado ya completado sigue siendo un éxito idempotente. Los archivos de cola v1 existentes se actualizan in situ en su siguiente ejecución.

---

## Matriz del ecosistema hermano

CloudLockFixer forma parte del ecosistema para escritorio y desarrolladores de **file-bricks** y **open-bricks**:

| Repositorio | Ámbito y especialidad | Rol en el ecosistema | Enlace |
|-------------|-----------------------|----------------------|--------|
| **file-bricks/CloudLockFixer** | Operaciones diferidas de archivos/carpetas y desbloqueo del filtro `cldflt` | Resiliencia del sistema de archivos local | [Repositorio](https://github.com/file-bricks/CloudLockFixer) |
| **doc-bricks/llm-note** | Cuaderno local de SQLite y texto plano para notas personales o de agentes | Complemento local para conservar notas sobre operaciones de archivos diferidas | [Repositorio](https://github.com/doc-bricks/llm-note) |
| **file-bricks/SoftwareCenter** | Portafolio de aplicaciones de escritorio y hub del entorno local | Cabina central de la estación de trabajo | [Repositorio](https://github.com/file-bricks/SoftwareCenter) |
| **file-bricks/knowledgedigest** | Motor de indexación y síntesis de conocimiento multifuente | Análisis de documentos de escritorio | [Repositorio](https://github.com/file-bricks/knowledgedigest) |
| **open-bricks** | Ecosistema paraguas de herramientas y software de código abierto | Gobernanza arquitectónica | [Repositorio](https://github.com/open-bricks) |
| **ellmos-ai/system-auditor** | Auditor del sistema multihost e inspector de configuraciones | Verificación operativa | [Repositorio](https://github.com/ellmos-ai/system-auditor) |
| **ellmos-ai/file-collect-sort-action** | Organización declarativa de archivos y automatización del ciclo de vida | Clasificador de archivos basado en invariantes | [Repositorio](https://github.com/ellmos-ai/file-collect-sort-action) |
| **dev-bricks/automizer-for-claude-desktop** | Puesta en escena segura de procesos e inyector de configuración | Automatización de escritorio agéntica | [Repositorio](https://github.com/dev-bricks/automizer-for-claude-desktop) |
| **doc-bricks/USR_pic2pic** | Conversión offline de formatos de imagen y control visual de calidad | Herramientas multimedia locales | [Repositorio](https://github.com/doc-bricks/USR_pic2pic) |
| **doc-bricks/USR_PDFunlock** | Acceso offline a PDF y gestor de seguridad de documentos | Utilidad de procesamiento de documentos | [Repositorio](https://github.com/doc-bricks/USR_PDFunlock) |

---

## Seguridad y privacidad

CloudLockFixer opera bajo una estricta política de seguridad **Zero-Egress & Local-First**:
- **Sin telemetría, analíticas ni llamadas de red:** Verificado mediante inspecciones estáticas automatizadas de importaciones AST en CI (`tests/test_metadata.py`).
- **Integridad criptográfica:** Todos los mecanismos de reserva `copy+delete` calculan hashes SHA-256 para garantizar la integridad de los datos antes de eliminar los originales.
- **Ejecución no privilegiada:** Se ejecuta íntegramente con permisos de usuario (`HKCU`, `~/.config/autostart`).
- Para conocer los procedimientos detallados de divulgación de vulnerabilidades y los SLA de respuesta, consulte [`SECURITY.md`](SECURITY.md).

---

## Contexto de descubrimiento

Frases de búsqueda útiles: `OneDrive access denied rename`, `cldflt.sys locked file`, `Windows Cloud Files filter copy delete fallback`, `OneDrive 0x8007016A file operation`, `Dropbox Google Drive iCloud locked folder retry` y `CloudLockFixer queue.txt`.

CloudLockFixer no es un desbloqueador genérico de archivos, una herramienta antimalware, un cliente de respaldo ni un sustituto del almacenamiento en la nube. Es un asistente de cola y reintento local para archivos que ya están bajo el control del usuario pero temporalmente bloqueados por un proveedor de sincronización en la nube.

## Estado y hoja de ruta

- **P1 (completado):** Núcleo (copy+delete, cadenas, reintento) · CLI (`add`, `list`, `cancel`, `retry`, `retry-all`, `run-now`) · `queue.txt` · Bandeja (con acción de reintento) · Inicio automático · Proveedor de OneDrive.
- **P2 (completado):** Menú contextual del clic derecho de Explorer (cascada en HKCU, opcional mediante selector en la bandeja).
- **P3 (completado):** Vigilante preventivo (supervisa la tasa de cambios de carpetas *configuradas* → pausa/reanuda el cliente de sincronización; acotado, solo estadísticas, no hidrata marcadores de posición online; opcional).
- **Pruebas:** `pytest`, 451 recopiladas; el reparto entre pasadas y omitidas depende de la plataforma — última ejecución registrada en Linux con Python 3.11: 448 pasadas, 3 omitidas, 0 fallos (cobertura: núcleo + P2/P3 + reintento/reanudación + i18n Tier-2 + multicloud incl. pCloud/Synology + Box + Nextcloud + bloqueo de manejador propio de directorio vacío + protección de montajes virtuales + escaneo de unidades + reintento duradero por defecto + visibilidad de tareas fallidas + regresiones de bloqueo de proveedor + contratos de directorios entre plataformas, XDG en Linux y LaunchAgent en macOS + suite automatizada de metadatos PEP 621 y zero-egress + límites configurables de reintentos y notificaciones de errores persistentes + pruebas de regresión de renombrado solo de mayúsculas/minúsculas + contratos bilingües de Mermaid y ecosistema + retroceso exponencial configurable).
- **Abierto/futuro:** Más adaptadores de proveedores; supresión opcional de relanzamiento del cliente de sincronización durante operaciones prolongadas.

Windows es el objetivo principal en el alcance empaquetado. El árbol de fuentes está además cubierto por pruebas de humo en Linux/macOS para la ruta principal sin GUI, incluyendo ciclos completos de inicio automático XDG en Linux y LaunchAgent en macOS. Los paquetes nativos y la integración real de clientes en plataformas de destino siguen abiertos.
Notas de diseño: [`docs/DESIGN.md`](docs/DESIGN.md).

## Licencia

MIT — consulte [LICENSE](LICENSE).

Este proyecto depende de **PySide6** (Qt para Python), bajo licencia **LGPL v3**. PySide6 se utiliza como una dependencia de terceros sin modificaciones.
