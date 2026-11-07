# Clash of Eras

Auto-battler tático desenvolvido em Godot 4, com tabuleiro hexagonal. O primeiro protótipo jogável é o combate local contra bot.

## Requisitos

- [Godot 4.7.2](https://godotengine.org/) — versão usada no desenvolvimento
- Windows para os scripts `.cmd` (Linux/macOS abrem o projeto direto no Godot)
- Docker (opcional, apenas para o servidor dedicado)

## Execução local

1. Abra o Godot 4.7.2.
2. Importe a pasta `RelicArena` (contém o `project.godot`).
3. Rode o projeto com **F5**.

No Windows, `EXECUTAR_JOGO.cmd` (raiz) abre o projeto automaticamente. O script aponta para um caminho fixo do executável do Godot — ajuste se o seu estiver em outro lugar. Também há `RelicArena/INICIAR_JOGO.cmd`.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `RelicArena/` | Projeto Godot: cliente (`client/`), servidor dedicado (`server/`), cenas, dados e assets |
| `dist/` | Build web publicada na Vercel |
| `Guia_Godot4/` | Documentação do projeto (`CEREBRO.md`, `HISTORICO_DE_BUGS.md`) |
| `Xadrez_Auto_Battler_Guia_Godot4/` | Guia da versão anterior, mantido como histórico |
| `APKs/`, `atlas_jogo/`, `revisoes/`, `referencias_futuras/` | Builds Android, arte, revisões e referências |

## Servidor dedicado

```bash
docker build -t clash-of-eras .
docker run -p 8910:8910 clash-of-eras
```

O container roda o Godot em modo headless com `RelicArena/server/dedicated_server.gd` e expõe a porta `8910`.

## Web

O build em `dist/` é publicado na Vercel (`vercel.json`). Os headers `Cross-Origin-Opener-Policy` e `Cross-Origin-Embedder-Policy` são necessários para os recursos web do Godot.

## Documentação

- `AGENTS.md` — instruções, decisões e direção técnica do projeto
- `Guia_Godot4/CEREBRO.md` — memória de trabalho e regras de precedência
- `Guia_Godot4/HISTORICO_DE_BUGS.md` — histórico de bugs investigados
