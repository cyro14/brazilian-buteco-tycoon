# Boteco Tycoon — Bar do Zé
**Game Design Document (GDD) & Bíblia de Design Visual**

---

## 1. Visão Geral

* **Título:** *Boteco Tycoon — Bar do Zé*
* **Gênero:** Simulação de Gestão / Tycoon Incremental
* **Plataforma:** Web (Desktop & Mobile responsivo, offline-first com `localStorage`)
* **Pilar Principal:** A nostalgia do *Lemonade Tycoon* (tomada de decisão diária rápida, impacto do clima/eventos e fluxo de telas separadas) unida à progressão satisfatória de uma **árvore incremental de 6 ramos** e à cultura brasileira de boteco.

---

## 2. Arquitetura de Telas (Fluxo *Lemonade Tycoon*)

O jogo roda em tela cheia (`100vw × 100vh`, sem rolagem de página inteira) dividido em **4 telas principais**:

1. **Tela Inicial (`Title Screen`):** Fachada do *Bar do Zé* ao fundo, título em destaque e botões `NOVO JOGO` e `CONTINUAR`.
2. **Hub Diário (Preparação):**
   * **Barra Superior (HUD):** Dia atual, Previsão do Tempo, pílulas de Estoque (Cerveja, Gelo, Limão/Cachaça, Petiscos), barras de Popularidade/Satisfação e Caixa (`R$`).
   * **Sub-telas:**
     * `INÍCIO` — Jornal do Bairro (clima + evento aleatório), prévia ao vivo do bar e grade de navegação por ícones. Mostra também o nível atual do bar (botão `TROCAR DE BAR`) e o liga/desliga do Fiado do Zé (quando destravado).
     * `ESTOQUE` — Compra de insumos em pacotes com controles `− / +`, subtotal do carrinho e botão `COMPRAR`.
     * `CARDÁPIO` — Sliders de preço e opção de receita (`Padrão` / `Caprichado`) exibindo custo unitário e margem. Inclui o Combo do Torcedor (quando destravado).
     * `MELHORIAS` — Árvore incremental visual com 6 ramos encadeados, linhas SVG, filtros por ramo e painel lateral de inspeção/compra.
     * `MARKETING` — Ações diárias de divulgação para atrair movimento e aumentar popularidade. Anúncio na Rádio e Banca de Troca aparecem aqui quando destravados na árvore.
     * `OPINIÕES` — Pensamentos dos clientes no estilo *RollerCoaster Tycoon*, com filtro por sentimento (`Felizes`, `Neutros`, `Reclamações`), resumo agrupado (`6x "..."`) e feed recente.
     * `TROCAR DE BAR` — Meta de progressão do jogo (§9): os 4 níveis do bar, com custo, reputação exigida, efeitos e mudança visual da fachada.
     * `RESULTADOS` — Atalho para rever o último caderno de fechamento.
   * **Barra Inferior:** `MENU PRINCIPAL` e `ABRIR O BAR`.
   * **Aviso de Estoque Baixo (Modal):** Antes de abrir o bar, verifica estoques críticos (ex.: `<= 10` ou `0 / ESGOTADO`) com as opções `IR AO ESTOQUE` ou `ABRIR ASSIM MESMO`.
3. **Tela de Expediente (Operação ao Vivo):**
   * Cena em tela cheia com clientes chibi animados chegando pela calçada, sentando nas mesas, balões de desejo/reação, figurantes atravessando a rua, controles de velocidade (`1x`, `2x`, `4x`), botão `⏸ PAUSAR` (congela relógio, clientes, fila e vídeo do dia; vira `▶ CONTINUAR` para retomar, com selo `⏸ PAUSADO` no HUD) e botão `ENCERRAR DIA`. Ritmo do expediente (card #40): em `1x` o dia dura ~48 segundos (12h às 20h em tempo de jogo), para dar tempo de acompanhar os clientes; `2x` dura ~24s e `4x` ~12s. O vídeo do dia passando acompanha o relógio (roda à metade da velocidade do jogo em `1x`).
   * **Painel de Recursos no topo (card #41):** faixa horizontal com as quantidades dos 4 estoques críticos (Cerveja, Gelo, Limão & Cachaça, Petiscos) e a Reputação (⭐), visível em qualquer tamanho de tela e atualizada ao vivo conforme as vendas; a pílula fica âmbar com ≤10 (BAIXO) e vermelha com 0 (ESGOTADO), nos mesmos limites do aviso de estoque baixo, para o jogador decidir fechar o dia antes de perder clientes — e reputação — por falta de estoque.
   * **Fila e paciência:** a demora no atendimento forma fila na janela do balcão (um cliente por vez, na ordem de chegada; o Sobrinho no Caixa despacha rápido e, sem ele, a fila anda devagar); quem espera tem paciência e fica irritado com a demora (😠, depois 😤, com barra de paciência sobre a cabeça e reclamação nas Opiniões), desistindo da fila se a paciência acabar — cliente perdido, satisfação menor e linha própria no Caderninho.
   * **Tempos de preparo (card #18):** cada drink e comida tem seu tempo próprio de preparo (cerveja/refri rapidinhos, suco e coxinha rápidos, caipirinha e calabresa médios, picanha e combo demorados — ver §8): o preparo soma ao tempo até o atendimento e segura a janela do balcão; o Chapeiro acelera as comidas. O Cardápio mostra o preparo de cada item.
   * **Interações ativas:** clicar no cliente esperando para atender rápido (+bônus) e clicar no **Cachorro Caramelo** para ganhar Popularidade.
4. **Tela de Fechamento (Caderninho de Caixa):**
   * Resumo do dia: Faturamento, Aluguel/Luz/Água, Gelo derretido, Clientes perdidos, Satisfação, Reputação ganha e Lucro Líquido. Inclui linhas separadas para Renda extra (sinuca), Segundos pedidos (caixa de som), Combo do Torcedor, Álbum de Figurinhas, Fiado recebido / Calote / Fiado a receber e a reposição do Gerente de Compras.
   * Botões `VER OPINIÕES` e `PRÓXIMO DIA`.

---

## 3. Core Loop (Ciclo de Jogo)

1. **Manhã (Planejamento):** Checar clima e Jornal do Bairro, repor estoque, ajustar preços/receitas, ativar marketing e comprar melhorias na árvore.
2. **Tarde/Noite (Operação):** A porta de aço sobe, clientes entram e consomem conforme clima, preço justo e estoque. Em dias de chuva, chegam de guarda-chuva (e fecham sob o Toldo Retrátil, se comprado).
3. **Madrugada (Fechamento):** Apuração de lucro/prejuízo, derretimento de gelo, compra automática do Gerente de Compras (se destravado), acerto do fiado do dia anterior e avanço para o próximo dia.
4. **Meta de longo prazo:** Juntar caixa e reputação para **trocar de bar** (§9) — do Bar Residencial Simples até o Bar Chique — com fachada nova a cada nível.

---

## 4. Árvore Incremental (6 Ramos Encadeados)

Todos os upgrades geram impacto econômico e, nos móveis/estrutura, **impacto visual direto** no cenário do *Bar do Zé*:

### Ramo 1 — 🍺 Bebidas
| Nó | Pré-requisito | Custo | Efeito |
| :--- | :--- | :---: | :--- |
| **Cerveja Litrinho** | Inicial | Grátis | Produto inicial de balcão. |
| **Garrafa 600ml** | Litrinho | R$ 110 | Aumenta o valor percebido e o preço justo da cerveja. |
| **Caipirinha da Casa** | Garrafa 600ml | R$ 180 | Destrava a venda de Caipirinha com alta margem. |
| **Chopp Artesanal** | Caipirinha | R$ 340 | +30% de margem nas bebidas e +movimento em dias quentes. |

### Ramo 2 — 🍢 Culinária
| Nó | Pré-requisito | Custo | Efeito |
| :--- | :--- | :---: | :--- |
| **Amendoim & Torresmo** | Inicial | Grátis | Petisco inicial de balcão. |
| **Estufa de Salgados** | Amendoim | R$ 140 | Destrava Coxinha/Bolinho (aparece no balcão). |
| **Porção de Calabresa** | Estufa | R$ 240 | Mais vendas e valor em dias nublados/frios. |
| **Picanha na Chapa** | Calabresa | R$ 420 | Prato premium de alto lucro e reputação. |
| **Combo do Torcedor** | Calabresa | R$ 300 | Destrava o Combo do Torcedor no Cardápio: 1 cerveja + 1 petisco com preço próprio (slider e margem próprios). Vende muito mais em Dia de Jogo do Brasil; o cliente aparece com balão duplo e o Caderninho separa o faturamento do combo. |

### Ramo 3 — 📺 Móveis & Estrutura (com bifurcação)
| Nó | Pré-requisito | Custo | Efeito |
| :--- | :--- | :---: | :--- |
| **Mesas de Plástico** | Inicial | Grátis | Estrutura inicial na calçada. |
| **Freezer -4°C** | Mesas de Plástico | R$ 180 | Reduz perda de gelo em 50% (aparece no bar). |
| **TV de Futebol** | Mesas de Plástico | R$ 210 | +Movimento e +tolerância ao preço (aparece na parede). |
| **Toldo Retrátil** | Freezer **OU** TV | R$ 260 | Protege os clientes da chuva (fecham o guarda-chuva). |
| **Luzinhas & Madeira** | Toldo Retrátil | R$ 360 | +30% movimento, +satisfação e varal de luzinhas. |

### Ramo 4 — 🧑‍🍳 Equipe & Automação
Equipe e Funcionários são o mesmo ramo: o antigo Ramo 6 — Funcionários foi mesclado aqui. O Garçom (contratação simples) convive com o Garçom Mestre (evolução máxima do atendimento).

| Nó | Pré-requisito | Custo | Salário/dia | Efeito |
| :--- | :--- | :---: | :---: | :--- |
| **Sobrinho no Caixa** | — | R$ 150 | R$ 8 | Agiliza o atendimento no balcão em 30%. |
| **Chapeiro** | Sobrinho | R$ 230 | R$ 12 | +25% de lucro e velocidade nas porções. |
| **Garçom Mestre** | Chapeiro | R$ 340 | R$ 17 | Reduz drasticamente o tempo de espera na fila. |
| **Gerente de Compras** | Garçom Mestre | R$ 450 | R$ 23 | Repõe cerveja e gelo automaticamente todo início de dia. (Antes chamado de Compra Automática — só o nome mudou.) |
| **Garçom** | — | R$ 180 | R$ 9 | Funcionário contratado: agiliza o atendimento no balcão (fila anda mais rápido). |
| **Faxineiro** | Garçom | R$ 150 | R$ 8 | +Satisfação a cada atendimento e menos reclamação quando um cliente é perdido. |
| **Fiado do Zé** | Garçom Mestre | R$ 260 | — | Destrava o Fiado do Zé (liga/desliga na tela inicial): freguês satisfeito consome agora e paga amanhã. +Movimento e +satisfação enquanto ligado. O valor aparece como "a receber" no Caderninho e é pago no dia seguinte (chance maior na Sexta-feira de pagamento; calote se a reputação estiver baixa). |
| **Freguês Fiel** | Fiado do Zé | R$ 240 | — | Freguês satisfeito vira habitué (estrela sobre a cabeça) e volta no dia seguinte com pedido maior (+R$ 2,00), mais paciência e tolerância a preço maior. Se for mal atendido ou faltar estoque, some por 3 dias. |
| **Barman** | Garçom | R$ 280 | R$ 14 | Especialista em bebidas: a caipirinha fica pronta 30% mais rápido (6 → 4 passos) e +0,4 de satisfação ao servir cerveja ou caipirinha. Aparece no bar quando contratado. |
| **Segurança** | Garçom Mestre | R$ 300 | R$ 15 | Em noites de show e Dia de Jogo, clientes impacientes esperam 50% mais tempo antes de ir embora bravos. Aparece no bar quando contratado. |
| **Músico da Casa** | Show ao Vivo | R$ 350 | R$ 18 | O show ao vivo ganha alma: +0,8 de satisfação enquanto o show rola e +10% de movimento nas noites de show. Aparece no bar quando contratado. |

> **Salário diário (card #36):** todo funcionário contratado — Sobrinho, Chapeiro, Garçom Mestre, Gerente de Compras, Garçom, Faxineiro, Barman, Segurança e Músico da Casa — recebe o salário acima no fim de cada dia de expediente, descontado do caixa junto com Aluguel / Luz / Água e mostrado no Caderninho como "Salários da equipe". O valor (≈ 5% do custo de contratação) aparece na descrição do nó antes da compra e no inspetor depois dela. Sem caixa, o salário fica no zero — ninguém é demitido por falta de dinheiro. Fiado do Zé e Freguês Fiel não são funcionários e não têm salário.

### Ramo 5 — 🎱 Entretenimento
| Nó | Pré-requisito | Custo | Efeito |
| :--- | :--- | :---: | :--- |
| **Sinuca** | — | R$ 300 | Gera R$ 14 de renda por hora de expediente. |
| **Caixa de Som** | Mesas de Plástico | R$ 190 | O freguês sentado fica mais tempo e tem 45% de chance de fazer um segundo pedido (20% mesmo sem ela). Diferente da ação diária "Som na Caixa" do Marketing. |
| **Show ao Vivo** | Sinuca **OU** Caixa de Som | R$ 420 | +35% de movimento e +satisfação. |
| **Anúncio na Rádio** | Caixa de Som | R$ 200 | Destrava a ação diária Anúncio na Rádio do Bairro no Marketing (R$ 70/dia): +40% de movimento e +3% Pop. Efeito maior em dia nublado ou de chuva (+60%). O Jornal do Bairro mostra a notinha da rádio. |
| **Banca de Troca** | Anúncio na Rádio | R$ 160 | Destrava a ação diária Banca de Troca de Figurinhas no Marketing (R$ 40/dia): +30% de movimento e +3% Pop. Efeito dobrado em Dia de Jogo do Brasil (+60%). |
| **Álbum de Figurinhas** | Banca de Troca | R$ 220 | Vende o álbum de figurinhas no balcão: R$ 12 por álbum a cada hora de expediente (3 por hora em Dia de Jogo do Brasil). Com ele, a Banca de Troca atrai ainda mais gente nos jogos do Brasil (+90% de movimento). |
| **Fliperama** | Sinuca | R$ 350 | Fliperama retrô no canto do bar: gera R$ 12 de renda por hora em fichas e +5% movimento (aparece na cena quando comprado). |

### Ramo 6 — 🎨 Decorações
| Nó | Pré-requisito | Custo | Efeito |
| :--- | :--- | :---: | :--- |
| **Quadro do Time** | — | R$ 120 | +3% movimento, +0,3 satisfação/atendimento. |
| **Planta na Porta** | Quadro do Time | R$ 160 | +3% movimento, +0,3 satisfação/atendimento. |
| **Letreiro Neon** | Planta | R$ 300 | +5% movimento, +0,3 satisfação/atendimento. |

---

## 5. Clima, Eventos e Feedback dos Clientes

* **Climas:** `Calorão` (gelo derrete mais rápido, alto movimento), `Sol Agradável`, `Nublado`, `Chuva Fina` (clientes com guarda-chuva; penalidade de movimento se não tiver Toldo Retrátil).
* **Eventos do Bairro:** Dia de Jogo do Brasil, Sexta-feira de pagamento, Calorão histórico, Frente fria, Cachorro Caramelo na porta, Domingo tranquilo.
* **Pensamentos (Estilo *RollerCoaster Tycoon*):** Frases dinâmicas geradas conforme o estado real do bar (preço caro, falta de gelo/estoque, chuva com ou sem toldo, TV de futebol, cerveja trincando no freezer, coxinha quentinha da estufa, Cachorro Caramelo, combo do torcedor, fiado, freguês fiel, rádio do bairro, banca de figurinhas, álbum de figurinhas).
* **Clientes Exigentes (Exigências de Reputação):** a partir de ⭐ 15 de reputação, parte dos clientes chega exigente (🎩): só aceita bebida/comida premium (Caipirinha, Chopp, Porção de Calabresa/Picanha ou Combo do Torcedor), espera mais conforto no bar (melhorias de estrutura e decoração) e tem pouca paciência (espera quase metade do tempo). Sem cardápio premium ou sem conforto, ele desiste na chegada; bem atendido, tolera preço maior e deixa R$ 3,00 de gorjeta. Chance de aparecer: 15% (Rep 15+), 30% (Rep 50+) e 45% (Rep 120+). O Jornal do Bairro avisa a faixa atual e o Caderninho separa exigentes atendidos e perdidos.
* **Clientes vivos:** o bar respira durante o expediente. Figurantes do bairro atravessam a rua sem entrar (no máximo 3 por vez). Quem entra senta numa das 2 mesas da calçada (4 lugares; sem lugar livre, fica em pé no balcão). Cliente sentado assiste à TV de Futebol quando ela está ligada e funcionando (balão 📺 e a paciência não cai enquanto assiste) e pode pedir de novo: 20% de chance de segundo pedido, 45% com a Caixa de Som. Com Garçom ou Garçom Mestre contratado, o atendimento é feito na mesa; sem garçom, o cliente levanta e vai até a janela do balcão pedir — a fila da janela atrasa o atendimento (+6 passos, +2 com o Sobrinho no Caixa) e rende um pouco menos de satisfação (-0,4). O Caderninho separa os pedidos feitos na janela e os passantes da rua.

---

## 6. Bíblia de Design Visual (Aquarela Minimalista & Nanquim)

### Por que o estilo minimalista?
Em jogos estilo *Lemonade Tycoon*, diversos clientes caminham e interagem simultaneamente. Um estilo **aquarela chapada / chibi minimalista** com contornos arredondados garante:
* **Legibilidade instantânea** dos balões de reação e da fila.
* **Animação leve e natural** (efeito *paper cutout* / *bounce* suave sem precisar de spritesheets complexos).
* **Alta consistência na geração por IA.**

### Paleta de Cores
* **Base / Papel:** Creme envelhecido (`#F5ECD7`) e Creme claro (`#FFFBF0`)
* **Contorno / Texto:** Sépia escuro (`#2C221E`)
* **Destaques:**
  * Amarelo-Ocre / Fachada: `#E5A93C`
  * Verde Garrafa / Lucro: `#3E7A4E`
  * Vermelho Tijolo / Alertas e Cadeiras: `#B84A39`
  * Azul Gelo / Clima: `#5B9BD5`

### Perspectiva
* **Corte frontal 2.5D de rua** (cenário amplo com calçada livre para animar os clientes da esquerda para a direita).

### Sufixo Padrão de Prompt (para assets de IA)
> `minimalist cozy 2D indie game art, simple chunky ink outlines, flat soft watercolor washes, rounded geometric shapes, clean uncluttered composition, subtle paper texture, charming storybook style, no realism, no intricate details, no digital gradients`

---

## 7. Roadmap de Evolução (Pós-MVP)
1. ~~Desbloqueio de novas fachadas (Fase 2: *Boteco da Esquina*, Fase 3: *Pé-Sujo de Respeito*, Fase 4: *Bar de Drinks & Petiscaria*, Fase 5: *Império da Boemia*).~~ **Implementado como Trocar de Bar (§9):** Bar Residencial Simples → Bar de Esquina → Bar de Bairro com Varanda → Bar Chique.
2. Efeitos sonoros leves (tilintar de copos, chuva ambiente, moeda no caixa).
3. Mais eventos aleatórios (fiscalização da prefeitura, falta de luz na rua, samba ao vivo).
4. ~~Substituição/integração opcional dos SVGs por sprites PNG recortados em aquarela minimalista.~~ **Implementado em parte em 2026-12-26:** os 21 arquétipos de clientes com arte do dono usam o recorte em aquarela (os 7 restantes seguem no chibi SVG por paleta) e os funcionários Garçom, Barman, Segurança e Músico da Casa usam a arte nova na cena (Sobrinho, Chapeiro, Garçom Mestre e Faxineiro seguem em SVG).

---

## 8. Ramos de Pesquisa (em definição)

O antigo Ramo 6 — Funcionários foi **mesclado no Ramo 4 — Equipe & Automação** (Garçom e Faxineiro agora vivem lá, com os mesmos custos e efeitos). Os ramos novos da árvore incremental, já implementados:

### Ramo 5 — 🎱 Entretenimento
| Nó | Efeito |
| :--- | :--- |
| **Sinuca** | Gera R$ 14 de renda por hora de expediente. |
| **Caixa de Som** | Faz os clientes ficarem no bar consumindo mais; requer mesa e cadeira. |
| **Show ao Vivo** | Evolução do ramo de Entretenimento. |
| **Anúncio na Rádio** | Destrava a ação diária na rádio do bairro (Marketing). |
| **Banca de Troca** | Destrava a banca diária de troca de figurinhas (Marketing). |
| **Álbum de Figurinhas** | Vende o álbum de figurinhas no balcão (R$ 12/hora, 3/hora em Dia de Jogo do Brasil) e aumenta o efeito da Banca de Troca nos jogos do Brasil (+90% de movimento). |
| **Fliperama** | Gera R$ 12 de renda por hora em fichas e +5% movimento. |

### Ramo 6 — 🎨 Decorações
* Quadro do Time, Planta na Porta e Letreiro Neon — itens de decoração com impacto visual e de satisfação.

### Em definição (backlog do quadro)
* **Clientes vivos** — **implementado** em 2026-12-25 (card #34): figurantes na rua, clientes sentados nas mesas assistindo à TV, segundos pedidos e atendimento na mesa com garçom ou na janela do balcão sem ele (ver §5).
* **Exigências de Reputação** — **implementado** em 2026-12-25 (card #17): clientes exigentes conforme a reputação (ver §5).
* **Vender álbum de figurinhas** — **implementado** em 2026-12-25 (card #3): álbum vendido no balcão e reforço da Banca de Troca nos jogos do Brasil (ver §4, Ramo 5).
* **Pessoas muito grandes** — **implementado** em 2026-12-25 (card #7): os clientes que andam medem agora uma fração da largura do palco (`5,5cqw` ≈ 44 unidades da cena de 800, a mesma altura dos funcionários) em vez de tamanho fixo em px — antes, em telas menores, eles ficavam gigantes perto da equipe — e os 5 funcionários (Sobrinho, Chapeiro, Garçom, Garçom Mestre e Faxineiro) ganharam o mesmo balanço suave de idle dos clientes, com atrasos diferentes.
* **Filas** — **implementado** em 2026-12-25 (card #35): sem garçom, todos os clientes pedem na janela do balcão, que atende um por vez, na ordem de chegada — quando o movimento passa o ritmo da janela, forma fila (contador de fila no HUD). Quem espera tem paciência (32 ticks contados desde a chegada; freguês fiel aguenta 50% a mais, exigente só 55%; assistir à TV na mesa pausa a paciência): na metade dela fica irritado (😠, depois 😤, barra de paciência verde→âmbar→vermelha e reclamação nas Opiniões) e, se a paciência acabar antes de ser atendido, desiste da fila (cliente perdido, −2 de satisfação, linha "😤 Desistiram na fila" no Caderninho). O Sobrinho no Caixa despacha a janela rápido (4 ticks entre atendimentos, 10 sem ele) e tocar no cliente impaciente atende na hora (+bônus).
* **Salário diário dos funcionários** — **implementado** em 2026-12-25 (card #36): Sobrinho R$ 8, Chapeiro R$ 12, Garçom Mestre R$ 17, Gerente de Compras R$ 23, Garçom R$ 9 e Faxineiro R$ 8 por dia de expediente; **ampliado** em 2026-12-26 com Barman R$ 14, Segurança R$ 15 e Músico da Casa R$ 18 por dia de expediente, descontados do caixa no fim do dia e mostrados no Caderninho como "Salários da equipe" (e no lucro líquido); o valor aparece na descrição do nó antes da compra e no inspetor depois dela (ver §4, Ramo 4).
* **Compra Automática Completa** (repor Limão & Cachaça e Petiscos também — depende do Gerente de Compras), **Funcionários devem aparecer no bar**.
* **Drinks e comidas com tempos diferentes de preparo** — **implementado** em 2026-12-25 (card #18): cada item tem seu tempo de preparo, em passos de simulação — cerveja e refri 2 (Rapidinho), café 3, suco 4 e coxinha 4 (Rápido), caipirinha 6 e calabresa 7 (Médio), picanha 10 e combo 8–12 (Demorado; combo = cerveja + petisco da vez). O tempo de preparo soma ao tempo até o atendimento automático (mesa ou balcão) e metade dele trava a janela do balcão entre um cliente e o próximo — pedido demorado segura a fila. O Chapeiro acelera o preparo das comidas e do combo em 40% (picanha 10 → 6), dando efeito mecânico real ao "+velocidade nas porções" do GDD §4. O Cardápio mostra o preparo de cada item (⏱ Rapidinho / Rápido / Médio / Demorado, com aviso do Chapeiro) e, ao servir um pedido demorado, o cliente pode comentar que valeu a espera nas Opiniões.
* **Botão de pausar simulação** — **implementado** em 2026-12-25 (card #42): botão `⏸ PAUSAR` junto aos controles de velocidade do expediente; pausar congela o relógio, os clientes, a fila (e a paciência), as animações do palco e o vídeo do dia, e mostra o selo `⏸ PAUSADO` no HUD; o botão vira `▶ CONTINUAR` e retoma tudo de onde parou (relógio, ticks e vídeo). Com o expediente pausado, o toque para atender o cliente na hora também espera. O botão só vale durante o expediente (não faz nada fora dele) e o estado de pausa zera ao abrir um novo dia ou ao encerrar o dia (ver §2, Tela de Expediente).

---

## 9. Trocar de Bar (Meta de Progressão)

A intenção original da ideia do jogo: o Zé começa num bar simples residencial e, juntando caixa e reputação, troca de bar até chegar num bar chique. Cada nível é comprado em sequência na sub-tela `TROCAR DE BAR` do Hub Diário (também acessível pelo botão na tela inicial do hub, que mostra o nível atual e o próximo com o custo).

A sub-tela mostra **um card por nível, com uma prévia visual da fachada daquele nível** — o próprio desenho da fachada em miniatura viva dentro do card, igual a uma screenshot do bar naquele nível — seguida de nome, custo, reputação exigida, efeitos e o estado do nível (atual, disponível para compra, bloqueado ou já comprado). Níveis ainda distantes aparecem com a prévia mais apagada.

| Nível | Nome | Custo | Reputação exigida | Efeitos | Visual da fachada |
| :--- | :--- | :---: | :---: | :--- | :--- |
| 1 | **Bar Residencial Simples** | Grátis (inicial) | — | Base (sem bônus). | Fachada ocre original. |
| 2 | **Bar de Esquina** | R$ 1.500 | ⭐ 15 | +15% movimento, +R$ 1,00 de tolerância ao preço justo. | Placa "ESQUINA DO ZÉ" na esquina + mesinha extra na rua. |
| 3 | **Bar de Bairro com Varanda** | R$ 4.000 | ⭐ 50 | +30% movimento, +R$ 2,00 de tolerância ao preço, +0,3 satisfação por atendimento. | Sacada com grade no sobrado + floreiras nas janelas. |
| 4 | **Bar Chique** | R$ 10.000 | ⭐ 120 | +50% movimento, +R$ 3,50 de tolerância ao preço, +0,5 satisfação por atendimento. | Moldura dourada na placa + estrelas + tapete vermelho na entrada. |

* Os custos são de longo prazo (um dia bom lucra algumas centenas de reais): a Esquina chega em poucos dias de jogo, a Varanda em cerca de duas semanas e o Bar Chique é a meta final.
* Trocar de bar também dá +10 de reputação e +8% de popularidade na hora.
* A legenda da prévia do bar no hub mostra sempre o nível atual (ex.: `📍 Bar do Zé • Bar de Esquina`).
