# Cuadro del motor — Glyvex-Engine (fork de Strata)

Fecha: 2026-12-03 · Checkout analizado: `03bb4f48b` (release prep 0.2.24 / engine **0.1.72**) · Licencia: **MIT** (upstream Niko1221 + contribuidores)

> Documento de trabajo LOCAL (no versionado). Fuente: análisis del clon + evidencia del server (A/B 2026-12-03, BUILD.json del engine de producción).

## 1. Identidad del motor

| Campo | Dato |
|---|---|
| Qué es "el engine" | **4 binarios con versionado independiente**: `strata` (Qwen-family, nuestro caso), `strata-inkling`, `strata-hy4`, `strata-vision` |
| Lenguajes | C++ (core), CUDA, HIP, SYCL, Metal; Python/TS solo en capas superiores (terminal/app) |
| Tamaño propio | **814k LOC / 1.986 archivos** (excluye `third_party` 113.8k LOC) |
| Build | CMake; target `strata` definido en `engine/cmake/strata_gpu_engine.cmake:550` |
| Tests | 477 registros `add_test()`, 337 ficheros `*_test.*` (183 co-localizados en `engine/src/**`); `STRATA_BUILD_TESTS=OFF` en releases |
| Versionado real | SIN tags git 0.2.20→0.2.24 (último tag `v0.2.19`); fuente de verdad: `docs/data/release.json` + feed firmado Ed25519 (`tools/feed_tool.py`) |

## 2. Mapa de subsistemas (`engine/src/`, por peso)

| Subsistema | Archivos | Rol para nosotros |
|---|---|---|
| `kernels/` | 145 | kernels CPU/CUDA/HIP — donde vive la velocidad de decode |
| `core/` | 86 | núcleo del runtime |
| `hy4flash(+_gguf)` | 138 | familia de modelos HY4-Flash (nueva, no la usamos) |
| `split/` | 83 | repartición de capas GPU/host |
| `inkling2` | 75 | motor Inkling (no lo usamos) |
| `prefill/` | 43 | prefill — el A/B mostró empate aquí |
| `quant/` | 26 | cuantizaciones (Q4_K_M, SF4/MX8, FP8 K/V nuevos) |
| `image/` | 25 | visión/mmproj — **nuestro único patch de código vive acá** (via `terminal/tools/vision/own/`) |
| `mgpu/` `tp/` | 16 | multi-GPU / tensor-parallel |
| `spec/` | 10 | especulación (MTP/draft — lo usamos) |
| `ngram/` `artifact/` `program/` `platform/` | 21 | n-gram speculative, artefactos, plataforma |

## 3. Hardware y builds (el hallazgo central)

| Aspecto | Upstream | Implicación para nuestro fork |
|---|---|---|
| **Releases Linux** | **fat-bins multi-arch**: `60;61;70;75;80;86;120;89` + PTX (`tools/packaging/build_cuda_linux.sh:21-22`) | El binario descargado lleva TODOS los archs → subóptimo vs un build dirigido |
| **Build manual sin flags** | compila **solo sm_120** (`engine/cmake/backends/cuda.cmake`) | Sin flags propios, un build nuestro en la 3090 saldría MAL dirigido |
| **Nuestro engine de producción** | `BUILD.json: archs:[86]`, build local dirigido (0.1.63) | El build dirigido sm_86 es la hipótesis fuerte de por qué ganamos el A/B en decode (+4–8%) |
| **CI upstream** | `.github/workflows/backends.yml` compila **solo el target `strata`**, con archs menores; `strata-vision`/`inkling`/`hy4` fuera de CI | Hueco que un fork puede cubrir (nosotros usamos `strata` + `strata-vision`) |
| Backends | CUDA 12/13, HIP/ROCm, SYCL (Intel), Metal | Solo nos interesa CUDA sm_86 por ahora |

## 4. Ventana 0.1.63 → 0.1.72 (19-nov → 02-dic; lo que nos separa)

- **1.275 commits** (855 tocan `engine/`), 173 merges, **23 autores**. Volumen: hy4 65, CUDA 25, SYCL 21, HIP 20, Metal 13, prefill 13.
- Cambios relevantes para nosotros en upstream: **expert cache pineado opt-in (PR #7100)**, `--deterministic` (opt-in), rechazo de COMPACT mal dimensionado (#7571), correcciones multi-GPU (#6986), FP8 K/V por defecto en planes.
- Nuestro A/B midió: vanilla 0.1.72 (descargado) **más lento en decode** que nuestro 0.1.63 dirigido a sm_86. Falta desacoplar: ¿regresión upstream o binario genérico.

## 5. Deuda detectada en el propio upstream (dónde aportar es fácil)

1. Versiones desactualizadas en HY4: `hy4flash/sycl/sy_main.cpp:15`, `hy_main.hip.cpp:30`, `metal/hy4_metal_main.cpp:1485` dicen "0.1.67" con el proyecto en 0.1.72.
2. `engine/third_party/gufo` y `engine/third_party/libstrix` **sin LICENSE propio** → revisar ANTES de redistribuir binarios nuestros (afecta a la Suite si empaqueta el engine).
3. Tags git atrasados vs `release.json` (último tag v0.2.19).
4. CI no cubre los targets de visión/inkling/hy4.

## 6. Reglas upstream para contribuir (`.github/CONTRIBUTING.md`)

Prefijo `[Engine]` en títulos; **scope acordado antes de cambiar defaults**; features **opt-in**; default byte-identical; compilar todos los backends tocados. → Nuestro toque debe vivir en **archivos propios** (presets cmake, scripts de packaging, flags) sin editar defaults.

## 7. Propuestas de "nuestro toque" (ordenadas por valor/esfuerzo)

| # | Aporte | Qué es | Esfuerzo | Desbloquea |
|---|---|---|---|---|
| T1 | **Presets de build por GPU** (`cmake/glyvex/` propios, p. ej. `sm86.cmake` + script de empaquetado que emita `strata` + `strata-vision` dirigidos a `86`) | Elimina el fat-bin para nuestras 3090; reproduce la ventaja que medimos | Bajo (1 día en el fork) | Strata Embebido W1 (builds propios con manifest sha256) |
| T2 | **CI propia del fork** que compile `strata` + `strata-vision` sm_86 y publique releases con manifest | El punto de descarga que la Suite necesita; llena el hueco de CI upstream (vision fuera de CI) | Medio (1–2 días) | Instalador de engine W1 |
| T3 | **Subir a upstream el parche de diagnóstico de visión** (nuestro patch de 1 línea, ya verado en producción) | PR `[Engine]` menor, archivo intacto en upstream (`terminal/tools/vision/own/own_reader.cpp`) | Bajo (horas) | Elimina nuestra única divergencia de código |
| T4 | **Issue de benchmark upstream** con el A/B (24 mediciones, sm_86, 0.1.63 vs 0.1.72) + experimento 0.1.72 dirigido sm_86 | Decide si hay regresión real; contribución valiosa con datos | Medio (corrida en server) | Política de pin/upgrade informada |
| T5 | **Fix de versiones desactualizadas en hy4** (3 líneas) | PR cosmético upstream, goodwill | Trivial | — |
| T6 | **Fix de licencia de `third_party`** (proponer licencias o notar el hueco en un issue) | Necesario antes de redistribuir en la Suite | Bajo | Cumplimiento para empaquetar |

## 8. Decisiones pendientes (no bloqueantes)

- Dónde vive la autoridad de builds: releases del fork (`facebey/Glyvex-Engine`) vs manifests servidos por Glyvex — el feed upstream usa Ed25519; replicar o firmar propio.
- Mantener el pin 0.1.63 en el server hasta resolver T4, o probar el experimento primero.
- El patch T3: ¿PR directo o primero issue corta (upstream pide scope acordado)?
