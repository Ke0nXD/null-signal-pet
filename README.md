# Null Signal Codex Pet

Pet customizado para Codex, inspirado no clima de Serial Experiments Lain: mascote chibi silencioso, uniforme azul, cabelo curto escuro e cabo preto acoplado.

## Arquivos prontos

- `pet/pet.json`
- `pet/spritesheet.webp`

Para instalar em outro ambiente Codex, copie a pasta `pet` para:

```text
%USERPROFILE%\.codex\pets\null-signal
```

No destino, a estrutura deve ficar assim:

```text
%USERPROFILE%\.codex\pets\null-signal\pet.json
%USERPROFILE%\.codex\pets\null-signal\spritesheet.webp
```

## QA

- `qa/contact-sheet.png`: revisao visual das 9 linhas de animacao.
- `qa/validation.json`: validacao do atlas final.
- `qa/review.json`: validacao frame a frame.

Resultado da validacao:

- Atlas final: `1536x1872`
- Formato: `WEBP`
- Modo: `RGBA`
- Erros: nenhum
- Avisos: nenhum
- Borda magenta/rosa: corrigida com limpeza chroma-key suave e despill.

Os videos de preview nao foram gerados neste ambiente porque o executavel de video nao estava disponivel, mas o spritesheet, a contact sheet e as validacoes oficiais foram geradas com sucesso.

## Notas de geracao

- `running-left` foi derivado por espelhamento de `running-right`.
- As outras linhas foram geradas por subagentes e registradas pelo processo principal.
- `run-manifest/` guarda os manifestos de geracao para auditoria ou regeneracao futura.
