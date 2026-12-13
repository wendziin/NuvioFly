# NuvioFly

NuvioFly é um fork do **Nuviofy / Nuvio Legacy** que busca tornar a experiência **adaptável a celulares (mobile)** além das TVs, mantendo a fluidez e o visual do app original.

> Baseado em `jyan1992/nuviofy` (Nuvio Legacy fork). Objetivo: permitir uso confortável em dispositivos móveis (portrait/landscape, toque) sem perder a experiência de TV.

## O que mudou neste fork

- Manifesto Android ajustado para não forçar landscape e permitir `resizeableActivity`, facilitando uso em telas pequenas e multijanela.
- Workflow de GitHub Actions para compilar o APK automaticamente (debug, modo lite).
- Documentação e estrutura preparadas para evolução da UI mobile (InterfaceMode já presente no código base).

## Build

O build é feito via `tools/android.sh`. No GitHub Actions, o workflow `.github/workflows/build-apk.yml` compila um APK debug (modo lite).

Localmente (Linux/macOS):

```bash
NUVIO_APK_LITE=1 NUVIO_SEM_CURL=1 NUVIO_RUST_MKVCORE=0 tools/android.sh --debug-only
```

Requer Android SDK (NDK 27.2.12479018, CMake 3.22.1, platforms android-35), JDK 17.

## Aviso

NuvioFly não contém, hospeda ou distribui conteúdo. Apenas reproduz o que seus próprios add-ons, playlists e contas fornecem.

## Licença

GPL-3.0 (herdada do projeto base).
