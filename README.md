<p align="center">
  <img src="logo.svg" alt="Oura Logo" width="200" height="200">
</p>

<h1 align="center">Oura — Loop Engine</h1>

<p align="center">
  <b>Oura</b> (Ouroboros) es un servidor MCP para recopilar feedback y puntuar iteraciones.
  <br>
  El modo automático ejecuta las verificaciones configuradas; no genera ni aplica refactors.
</p>

<p align="center">
  <a href="https://github.com/MethodWhite/oura/releases"><img src="https://img.shields.io/badge/version-0.2.0-6C5CE7?style=for-the-badge" alt="Version"></a>
  <img src="https://img.shields.io/badge/Rust-00B894?style=for-the-badge&logo=rust" alt="Rust">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-BSL%201.1-6C5CE7?style=for-the-badge" alt="License"></a>
</p>

## Características

- **Loop Engine**: recopila feedback y calcula una puntuación automáticamente o a petición
- **Feedback configurable**: tests, lint, perfil y conectores MCP opcionales
- **Análisis**: los escaneos de seguridad y estilo reportan hallazgos y sugerencias; no editan archivos
- **Config**: TOML + env vars (`OURA_*`)

## Arquitectura

<p align="center">
  <img src="assets/architecture.svg" alt="Oura Architecture" width="800">
</p>

Oura está compuesto por **13 módulos** organizados en capas:

| Capa | Módulos | Responsabilidad |
|------|---------|-----------------|
| **Transporte** | `mcp/mod.rs` | Protocolo JSON-RPC 2.0 sobre stdio |
| **Dispatch** | `mcp/handlers.rs`, `mcp/resources.rs` | Enrutamiento de 20 herramientas MCP |
| **Motor** | `engine.rs`, `feedback.rs` | Ejecuta verificaciones configuradas y calcula puntuaciones; no modifica archivos fuente |
| **Análisis** | `agents.rs`, `profile.rs` | Escaneos de seguridad y estilo que reportan hallazgos y sugerencias |
| **Utilidades** | `fs_utils.rs`, `config.rs`, `events.rs`, `error.rs`, `types.rs`, `traits.rs` | Soporte: paths seguros, config, eventos, tipos |

## Instalación

```bash
cargo install --path .
```

O descarga el binario de [releases](https://github.com/MethodWhite/oura/releases).

## Configuración

```bash
# Iniciar config por defecto
oura --init

# O usar env vars
export OURA_GITHUB_TOKEN=ghp_xxx
export OURA_GITHUB_OWNER=MethodWhite
export OURA_GITHUB_REPO=my-project
export OURA_MAX_ITERATIONS=50
export OURA_CONVERGENCE_THRESHOLD=90.0
export OURA_GITHUB_ENABLED=true
export OURA_WORKING_DIR=/path/to/project
export OURA_CONFIG=/custom/path/config.toml
export OURA_QUIET=1
export OURA_ENABLE_UPDATE_CHECK=1
```

The startup update check is disabled by default. Set `OURA_ENABLE_UPDATE_CHECK=1` (also accepts `true`, `yes`, or `on`) to opt in to a background `git fetch` that only reports whether an update is available. This does not run `git pull` or rebuild; updates remain explicit through `oura_update`.

### Config file (`~/.config/oura/config.toml`)

```toml
[loop_engine]
max_iterations = 20
convergence_threshold = 90.0
feedback_sources = ["test", "lint"]

[github]
enabled = false
default_owner = "MethodWhite"
default_repo = "my-project"
auto_commit = false
auto_pr = false

# Optional external MCP connector — calls the named remote tools during feedback collection
# Enable only for tools whose effects you intend to allow.
# [connector]
# enabled = true
# server_url = "http://localhost:7438"
# tools = ["synapsis_mem_search"]
# auto_call = true
```

## Uso con MCP

Añade a `opencode.json` / `claude-code.json` / `cursor.json`:

```json
{
  "mcpServers": {
    "oura": {
      "type": "stdio",
      "command": "/path/to/oura"
    }
  }
}
```

### Herramientas MCP (21)

`oura_start_loop` runs configured feedback checks and scores their results. Automatic mode repeats those checks until the score reaches the threshold, a configured limit is reached, or the loop is stopped; it does not interpret the goal, generate refactors, or edit project source files. The default `test` and `lint` checks execute `cargo test --workspace` and `cargo clippy --workspace` in the configured working directory; they may create build artifacts. An enabled connector also calls the remote tools named in `[connector].tools` and may have effects on that remote service.

With `manual=true`, Oura waits for the caller to request each check through `oura_iterate`. The caller may inspect the feedback, make any desired edits independently, and then request the next check. Oura itself does not apply those edits.

| Tool | Descripción |
|------|-------------|
| `oura_start_loop` | Inicia un loop automático de feedback; `manual=true` espera checks solicitados por el caller |
| `oura_iterate` | Ejecuta un check manual y devuelve feedback y puntuación |
| `oura_loop_status` | Estado del loop actual |
| `oura_loop_stop` | Detiene el loop |
| `oura_results` | Resultados acumulados |
| `oura_configure` | Actualiza configuración (maxIterations, threshold, workingDirectory) |
| `oura_working_dir` | Set the working directory for Oura commands |
| `oura_connector` | Executes a named remote MCP tool; remote effects depend on that tool |
| `oura_plugin_load` | Experimental; la carga de plugins no está implementada |
| `oura_plugin_list` | Experimental; la gestión de plugins no está implementada |
| `oura_analyze_security` | Auditoría de seguridad (9 patrones) |
| `oura_analyze_code` | Análisis de clean code |
| `oura_analyze_project` | Escanea estructura del proyecto |
| `oura_check_integrity` | Placeholder; la comparación con una línea base no está implementada |
| `oura_guard_destructive` | Placeholder; no escanea ni bloquea operaciones |
| `oura_cleanup` | Limpia artefactos temporales |
| `oura_version` | Versión e información de build |
| `oura_update` | Comprueba actualizaciones; solo descarga y compila con `apply=true` si el checkout está limpio y sigue su rama upstream esperada |
| `oura_profile` | Detecta perfil del proyecto |
| `oura_verify` | Verifica licencias y dependencias |
| `mcp_call` | HTTP call to another MCP server (low-level; SSRF protected) |


## Calidad

| Métrica | Valor |
|---------|-------|
| Tests | 69 pasando |
| Clippy | 0 warnings |
| `unwrap()` en producción | 0 |
| Lenguaje | Rust |
| Licencia | BSL 1.1 |

## Licencia

BSL 1.1 — ver [LICENSE](LICENSE).

---

<p align="center">
  Hecho con 🦀 por <a href="https://github.com/MethodWhite">MethodWhite</a>
</p>
