# Grok Desktop — instaladores

Este repositorio guarda **apenas os instaladores** do Grok Desktop.
O codigo-fonte fica em repositorio privado.

## Baixar

Pegue sempre a versao mais recente em **[Releases](../../releases/latest)**.

## Instalar

1. Baixe o `GrokDesktop-Instalar-<versao>.exe`.
2. O Windows vai avisar que nao reconhece o editor (o arquivo nao e assinado):
   **Mais informacoes -> Executar assim mesmo**.
3. O instalador cria o atalho, registra o desinstalador e — se a maquina ainda
   nao tiver o **Grok CLI** — instala ele sozinho.
4. No app, entre com a **sua** conta Grok. Nao usa API key.

## Requisitos

- Windows 10/11 x64
- Conta Grok propria

## Atualizacoes

O app verifica esta pagina sozinho e avisa quando sai versao nova.

## Conferir o download

```powershell
(Get-FileHash .\GrokDesktop-Instalar-0.1.0.exe -Algorithm SHA256).Hash
```

O hash correto de cada versao esta nas notas da release.
