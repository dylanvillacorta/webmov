# Directrices del Proyecto — WebMov (AGENTS.md)

> Este archivo complementa las reglas globales de `agent-rules` (instaladas en `~/.claude/CLAUDE.md` y `~/.gemini/GEMINI.md`) y solo contiene lo específico de este proyecto, que prevalece en lo específico. Las 3 puertas (G1–G3) y la sección *Prohibido* globales no se relajan aquí.

Este repositorio contiene **WebMov**, un pipeline programático de generación de video vertical (9:16) para redes sociales construido con **React**, **Remotion** y **FFmpeg**.

---

## Reglas Específicas del Proyecto

1. **Principio de Fuente Única de Verdad (SSOT):**
   * Los insumos humanos/externos residen en `projects/<nombre>/sources/` (audio, letras `.lrc` o `.json`, assets).
   * La carpeta `projects/<nombre>/generated/` es una **caché efímera y derivada** creada exclusivamente por `npm run prepare`.
   * **Nunca** hagas que los componentes de React lean directamente de `sources/`. React consume exclusivamente `generated/`.
   * **Nunca** edites manualmente archivos en `generated/`. Las correcciones se realizan en `sources/` y se reejecuta `prepare`.

2. **Determinismo Estricto Cuadro a Cuadro (Remotion):**
   * En Remotion el tiempo se mide en **cuadros (frames)**, no en segundos ni tiempo real.
   * Utiliza siempre `useCurrentFrame()` y `useVideoConfig()`.
   * Prohibido el uso de `Date.now()`, `performance.now()`, `requestAnimationFrame` o números aleatorios sin semilla dentro de las composiciones de video.

3. **Comandos, Verificación y Puertos de Red:**
   * `npm run prepare -- --project <nombre>`: Procesa audio (MP3/WAV/FLAC) a FFT/ritmos y normaliza letras a `generated/`.
   * `npm run start`: Lanza **Remotion Studio** para desarrollo visual y previsualización interactiva (puerto base `30900`).
   * `npm run render -- --project <nombre> --profile [tiktok|whatsapp]`: Renderiza con `@remotion/renderer` inyectando perfiles FFmpeg.
   * `npm test`: Ejecuta la suite de pruebas con Vitest (el hook `pretest` corre `npm run prepare -- --project sample`). También disponibles `npm run test:unit`, `npm run test:integration`, `npm run test:components` y `npm run test:e2e`.
   * **Ciclo de `prepare` en `package.json`:** Dado que `prepare` es un hook nativo de npm que se ejecuta tras `npm install`, en nuevos worktrees el script `"prepare"` debe tolerar llamadas sin parámetros o `npm install` debe ejecutarse con `--ignore-scripts`.
   * **Puertos de red locales:** El rango libre y reservado para este proyecto en local es **`30900` a `30999`** (para Remotion Studio, servidores de preview o instancias concurrentes en Orca, ej. `--port 30900`, `30901`, etc.).
   * **Manifiesto de dependencias (G3):** `package.json` (gestor `npm`, `package-lock.json`).

4. **Utilidad Local de Sincronización:**
   * Para actualizar `develop` de forma no destructiva (solo `fetch` y `pull --ff-only`, abortando si hay cambios locales o divergencia):
     * PowerShell: `powershell -ExecutionPolicy Bypass -File scripts/sync-develop.ps1`
     * Bash: `./scripts/sync-develop.sh`

---

## Documentación de Referencia

* Consulta [ARCHITECTURE.md](./docs/planning/ARCHITECTURE.md) para detalles exhaustivos de esquemas (`_meta`), perfiles FFmpeg y arquitectura.
* Consulta [PIPELINE.md](./docs/planning/PIPELINE.md) para los diagramas de flujo y ciclo de vida de ejecución paso a paso.
* Consulta [ROADMAP.md](./docs/planning/ROADMAP.md) para la secuencia de hitos y criterios de aceptación.
* Consulta [README.md](./README.md) para visión general del proyecto.
