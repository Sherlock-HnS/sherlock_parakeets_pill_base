# Sherlock HnS | Parakeet's Pill Base

Base de pills usada pelo servidor **Sherlock HnS**: uma cópia da base *Enhanced Parakeet's Pill Base*
(`pk_pills`) com as adaptações necessárias para rodar dentro do gamemode
[`sherlockhns_gamemode`](https://github.com/Sherlock-HnS/sherlockhns_gamemode).
Os packs de pills do servidor (por exemplo [`tjoc-pill-pack`](https://github.com/Sherlock-HnS/tjoc-pill-pack))
dependem desta base e não dependem da versão original.

> **Aviso:** a base original pertence aos seus autores, que mantêm todos os créditos pela criação.
> As mudanças deste repositório são adaptações de compatibilidade e não representam autoria sobre o trabalho original.

## O que mudou em relação à original

- **Mortes por contato e por investida** passam pela Kill API do gamemode (`SherlockHNS.Kill`, `FindVictim`,
  `KillTouching`) em `pill_ent_phys` e `pill_ent_costume`. Sem o gamemode carregado, o comportamento original
  (`TraceHullAttack`) continua valendo.
- **Cache** de ossos físicos, tabelas e sequências de animação de costume, para tirar custo do tick.
- **Correções**: restauração de movimento depois de remover a pill; o cliente não tenta remover a entidade da pill;
  ajuste de velocidade (`speed fix`).

O histórico completo está nos commits; cada mudança vem com a mensagem do que foi feito.

## Estrutura

| Pasta | Conteúdo |
| --- | --- |
| `lua/` | Núcleo da base (`pk_pills`), pills de exemplo, armas (`pill_wep_*`) e efeitos |
| `materials/` | Texturas e sprites usados pelas pills |
| `sound/` | Sons das pills |
| `workshop-preview.png` | Miniatura do item no Workshop |
| `.github/workflows/` | Publicação no Steam Workshop |

A raiz do repositório **é** a raiz do addon: o workflow empacota só `lua/`, `materials/` e `sound/`.

## Publicação no Workshop

O workflow `publish-workshop.yml` valida e, na `main`, publica o addon.

1. Configure os *secrets* `STEAM_USER`, `STEAM_PASS` e `STEAM_SHARED_SECRET`.
2. Primeira publicação: rode o workflow manualmente na `main` com `create_new` marcado e guarde o ID gerado
   na variável de repositório `WORKSHOP_ID`.
3. Depois disso, todo push na `main` que mude `lua/`, `materials/`, `sound/` ou a miniatura atualiza o item.
   Sem `WORKSHOP_ID`, o push só valida e **não** publica.

Pull requests e branches de trabalho só validam o pacote (GMA gerado sem envio à Steam).

## Branches

| Branch | Uso |
| --- | --- |
| `main` | Versão estável; é a única que publica no Workshop |
| `claude/*`, `feat/*`, `fix/*`, `docs/*` | Trabalho em andamento; apagar depois de mesclar |

## Contribuição

Abra a mudança numa branch própria e envie um pull request para a `main`. Mantenha a base compatível com os packs
que dependem dela (`pk_pills.*`) e não reintroduza arquivos de sistema (`.DS_Store`) — o `.gitignore` já os cobre.
