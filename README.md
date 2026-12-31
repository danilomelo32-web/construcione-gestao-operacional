# CONSTRUCIONE | Gestão Operacional — PWA

Este repositório contém a camada instalável (PWA) para abrir o aplicativo existente do Google Apps Script em modo standalone.

## Arquivos
- `index.html`: abre o aplicativo Apps Script dentro de uma janela de aplicativo.
- `manifest.json`: nome, ícones e modo standalone.
- `service-worker.js`: mantém em cache apenas a estrutura PWA; os dados operacionais continuam no Google Apps Script/Sheets/Drive.
- `icons/`: ícones 192 e 512.

## Publicar
1. No GitHub, envie todos os arquivos e a pasta `icons` para a raiz do repositório (branch `main`).
2. Abra Settings → Pages.
3. Em Build and deployment, selecione Deploy from a branch.
4. Branch: `main`; folder: `/ (root)`; clique Save.
5. Aguarde o endereço `https://danilomelo32-web.github.io/construcione-gestao-operacional/`.

## Instalar no Android
Abra o endereço do GitHub Pages no Chrome ou Edge. No menu do navegador, escolha Instalar app ou Adicionar à tela inicial.

Observação: esta PWA é uma camada de instalação. O sistema e os dados continuam sendo servidos pelo endereço atual do Google Apps Script. A instalação não converte o Apps Script em um backend independente nem disponibiliza os dados offline.
