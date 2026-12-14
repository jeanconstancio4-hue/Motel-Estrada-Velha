# Motel Estrada Velha — Android

Projeto Android nativo (Java + WebView) que executa o jogo HTML original em tela cheia e orientação horizontal fixa.

## Compilação

O GitHub Actions compila automaticamente ao enviar para `main` ou `master`. Também pode ser iniciado manualmente em **Actions → Compilar APK Android → Run workflow**.

APK gerado: `app/build/outputs/apk/debug/app-debug.apk` (artefato `Motel-Estrada-Velha-APK`).

## Observações

- O jogo original foi mantido em `app/src/main/assets/index.html`.
- O jogo carrega Three.js e fontes externas por CDN; é necessária conexão com a internet na primeira execução/para esses recursos.
- Orientação travada em paisagem (`landscape`) e navegação imersiva.
