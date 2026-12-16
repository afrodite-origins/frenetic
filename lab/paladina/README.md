# Lab Paladina — frente gráfica (Muse × GPT Astra)

Laboratório gráfico isolado do RPG tático **Afrodite Origins Reimagined**.
Este diretório (`lab/paladina/`) é o ponto de trabalho da frente gráfica no
repositório `afrodite-origins/frenetic`, branch `muse/paladina-v1`.
O jogo principal e a publicação continuam com o GPT Astra/Codex; aqui nada
é deployado e a `main` não é alterada.

## Estado atual (2026-12-15)

- `main` do frenetic registrada em `6798a62d3254d70e91b135b19755c468d0c00fd1`.
- Protótipo antigo de hordas preservado em `archive/frenetic-hordas`,
  apontando para o mesmo SHA da `main` (conferido na criação da branch).
- Branch de trabalho `muse/paladina-v1` criada a partir da `main`.
- **Bloqueio de visibilidade (ver ENTREGA.md):** este repositório é público
  e o `afrodite-reimagined` é privado. O código da variante B da Paladina
  (PR #1 do Reimagined, `muse/character-models` @ `2df841d2`) **não foi
  copiado para cá** até o proprietário decidir como tratar a visibilidade.

## Direção

- Referência principal: prancha Sombra Rubra (6 posturas), identidade,
  proporções (~5,5 cabeças), cabelo marfim, rosa vermelha, paleta
  rubi/vinho/preto/marfim/dourado.
- Postura ofensiva da Paladina: escudo nas costas, espada a duas mãos em
  diagonal baixa (foto de referência mais recente substitui só essa postura).
- Defensiva: capa rubi, armadura escura robusta com peitoral inteiriço,
  ombreiras amplas, camadas sobre os quadris, escudo de coração com
  espinhos à frente e projetado para a esquerda/fora, espada larga baixa.
- Variante escolhida pelo proprietário: **B, adulta meio-termo**.
  Alternativas A/C/D preservadas no Reimagined para comparação.
- Evolução de equipamento em 8 estágios (0–7), padrão **6 Rubi Negro**:
  0 corpo base · 1 couro/bronze · 2 prata · 3 prata ornamental ·
  4 aço azul · 5 branco dourado · 6 rubi negro · 7 Rosa Selvagem.
  Escudo e espada únicos por conjunto (forma, não só cor).
- Evitar: aspecto de brinquedo/lego, anatomia infantil, armadura colada
  à pele, ornamento excessivo que prejudique a leitura tática.

## Contrato de interface (documentado, sem código privado)

O laboratório deve expor um modelo procedural Three.js/WebGL 2 com:

- criação do modelo a partir de uma raiz e de opções
  `{ postura: 'defensiva' | 'ofensiva', tier: 0..7 }` (padrão tier 6);
- atualização por frame com tempo e estado de animação;
- estados: idle, combatIdle (respiração, transferência de peso, cabelo/
  capa/equipamento secundários), walk, run, aim (preparação por habilidade
  acompanhando a direção), cast, attack, hit, dodge, block, death,
  victory e transição de postura nos dois sentidos;
- na ofensiva, contato das duas mãos na espada preservado em respiração,
  mira, caminhada, corrida e reação ao dano; encaixe de capa e cabelo
  conferido com o escudo nas costas;
- movimento pelo caminho real das casas; corrida a partir de 75% dos PM
  totais arredondado para cima (3 PM: 1–2 casas caminhada, 3 corrida);
- prévia executável com órbita 360°, zoom, câmera tática alta, fundo
  neutro e iluminação de Forja, comparando B atual × B refinada sob a
  mesma câmera e luz, com métricas medidas (draw calls/triângulos/FPS
  só quando medidos, com resolução e dispositivo).

## Como executar a prévia

Pendente da decisão de visibilidade em ENTREGA.md. Quando o laboratório
executável entrar nesta branch, ele será uma página estática sem build e
sem dependências pagas, servida por qualquer servidor HTTP local a partir
da raiz do repositório, abrindo `lab/paladina/index.html`.
Nenhum caminho do PC do proprietário pode ser requisito.
