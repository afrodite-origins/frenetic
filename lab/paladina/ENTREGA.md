# ENTREGA — Lab Paladina v1 (Muse, 2026-12-15)

## Verificação de acesso e visibilidade (feita antes de copiar qualquer código)

| Repositório | Visibilidade | HEAD consultado |
|---|---|---|
| `afrodite-origins/frenetic` | **público** (`private: false`) | `main` @ `6798a62d3254d70e91b135b19755c468d0c00fd1` |
| `afrodite-origins/afrodite-reimagined` | **privado** (`private: true`) | `main` @ `62e66bdd58f0f90461ead0494fe3dbfb15214ce6` (10.5.1); `muse/character-models` @ `2df841d21ef44f4f306611de8cfff75d718dca87` (PR #1) |

Consulta feita pela busca de repositórios da organização e pela listagem
de commits das branches. As branches `archive/frenetic-hordas` e
`muse/paladina-v1` não existiam no frenetic (404) antes desta entrega.

## Bloqueio registrado

O briefing manda **não copiar código privado para um repositório com
visibilidade mais ampla**. Como o frenetic é público e o Reimagined é
privado, o código existente da variante B e da evolução de tiers
(`heroine.js`, `heroine-adulta.js`, páginas do laboratório em
`site/new/lab/muse-characters/`) **não foi copiado** para esta branch.
Também não foram copiadas as referências visuais nem capturas geradas a
partir desse código. A entrega da PR #1 permanece intacta no Reimagined
para revisão do Astra.

Decisão necessária do proprietário (ZAC), uma destas:

1. **Tornar o frenetic privado** — aí a variante B + tiers 0–7 entram
   aqui sem exposição, e o laboratório continua de onde parou (caminho
   mais rápido e com continuidade exata da B aprovada).
2. **Manter o frenetic público e reconstruir do zero** um laboratório
   original a partir da direção artística do briefing, sem reutilizar o
   código privado — viável, mas é retrabalho e a B refinada nasceria de
   novo, sem garantia de igualar a aprovada na primeira passada.
3. **Continuar no Reimagined** (PR #1) e usar o frenetic só como registro
   documental até a visibilidade mudar.

## O que foi feito nesta branch

- `archive/frenetic-hordas` criada a partir da `main`, conferida no
  mesmo SHA `6798a62d…` (protótipo de hordas preservado, sem sobrescrever
  referência existente e sem reescrever histórico).
- `muse/paladina-v1` criada a partir da `main`.
- `lab/paladina/README.md` — direção Sombra Rubra, variante B, tiers
  0–7 com padrão 6, contrato de interface documentado e como a prévia
  executável vai rodar.
- `lab/paladina/ENTREGA.md` — este arquivo.
- Nenhum deploy habilitado, `main` intacta, nenhum arquivo antigo apagado,
  jogo original/Cloudflare/Service Worker/Supabase não tocados, sem
  credenciais e sem serviços pagos.

## Arquivos a integrar (quando desbloqueado)

- Laboratório executável em `lab/paladina/` (página + módulos do modelo),
  alimentando comparador e evolução a partir da **mesma fonte de modelo**.
- Geometria de cobertura por tier (prioridade): couro com cobertura
  parcial, placas fechadas nos tiers altos, escudo/espada únicos por set,
  escudo afastado do corpo para a esquerda/fora.
- Comparação B atual × B refinada sob mesma câmera/luz, com capturas
  frente/perfil/costas/câmera alta e várias trocas de postura seguidas.
- Métricas só medidas: FPS, resolução, dispositivo e draw calls da
  captura real (headless não é aparelho real; gamepad físico e o olho do
  proprietário são o aceite final).

## Testes e problemas conhecidos

- Feitos: visibilidade dos dois repositórios, SHA da `main`, ausência
  prévia das duas branches, criação conferida das branches.
- Não feitos (dependem do desbloqueio): renderização do laboratório
  nesta branch, capturas novas, FPS/draw calls, gamepad, aparelho real.
- Pendência herdada da PR #1: geometria de cobertura por tier ainda é
  paleta + cobertura crescente + escudo/espada únicos; rosto, silhueta,
  mãos e transições são a prioridade do refino da B.

## Instruções para o GPT Astra

- Nada aqui altera o Reimagined: a PR #1 (`muse/character-models` @
  `2df841d2`) segue como está para a sua revisão/integração.
- Se o proprietário optar por tornar o frenetic privado, o Muse traz a
  B + tiers para `lab/paladina/` e registra aqui o SHA do push; a
  integração no jogo principal continua sua, a partir do que for aprovado.
- Regras de combate, PA/PM e publicação não foram tocadas; a regra dos
  75% dos PM está só documentada no README como contrato visual.
