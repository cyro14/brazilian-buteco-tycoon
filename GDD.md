# Boteco Tycoon — Bar do Zé
**Game Design Document (GDD) & Bíblia de Design Visual**

---

## 1. Visão Geral

* **Título:** *Boteco Tycoon — Bar do Zé*
* **Gênero:** Simulação de Gestão / Tycoon Incremental
* **Plataforma:** Web (Desktop & Mobile responsivo, offline-first com `localStorage`)
* **Pilar Principal:** A nostalgia do *Lemonade Tycoon* (tomada de decisão diária rápida, impacto do clima/eventos e fluxo de telas separadas) unida à progressão satisfatória de uma **árvore incremental de 4 ramos** e à cultura brasileira de boteco.

---

## 2. Arquitetura de Telas (Fluxo *Lemonade Tycoon*)

O jogo roda em tela cheia (`100vw × 100vh`, sem rolagem de página inteira) dividido em **4 telas principais**:

1. **Tela Inicial (`Title Screen`):** Fachada do *Bar do Zé* ao fundo, título em destaque e botões `NOVO JOGO` e `CONTINUAR`.
2. **Hub Diário (Preparação):**
   * **Barra Superior (HUD):** Dia atual, Previsão do Tempo, pílulas de Estoque (Cerveja, Gelo, Limão/Cachaça, Petiscos), barras de Popularidade/Satisfação e Caixa (`R$`).
   * **Sub-telas:**
     * `INÍCIO` — Jornal do Bairro (clima + evento aleatório), prévia ao vivo do bar e grade de navegação por ícones.
     * `ESTOQUE` — Compra de insumos em pacotes com controles `− / +`, subtotal do carrinho e botão `COMPRAR`.
     * `CARDÁPIO` — Sliders de preço e opção de receita (`Padrão` / `Caprichado`) exibindo custo unitário e margem.
     * `MELHORIAS` — Árvore incremental visual com 4 ramos encadeados, linhas SVG, filtros por ramo e painel lateral de inspeção/compra.
     * `MARKETING` — Ações diárias de divulgação para atrair movimento e aumentar popularidade.
     * `OPINIÕES` — Pensamentos dos clientes no estilo *RollerCoaster Tycoon*, com filtro por sentimento (`Felizes`, `Neutros`, `Reclamações`), resumo agrupado (`6x "..."`) e feed recente.
     * `RESULTADOS` — Atalho para rever o último caderno de fechamento.
   * **Barra Inferior:** `MENU PRINCIPAL` e `ABRIR O BAR`.
   * **Aviso de Estoque Baixo (Modal):** Antes de abrir o bar, verifica estoques críticos (ex.: `<= 10` ou `0 / ESGOTADO`) com as opções `IR AO ESTOQUE` ou `ABRIR ASSIM MESMO`.
3. **Tela de Expediente (Operação ao Vivo):**
   * Cena em tela cheia com clientes chibi animados chegando pela calçada, balões de desejo/reação, controles de velocidade (`1x`, `2x`, `4x`) e botão `ENCERRAR DIA`.
   * **Interações ativas:** clicar no cliente esperando para atender rápido (+bônus) e clicar no **Cachorro Caramelo** para ganhar Popularidade.
4. **Tela de Fechamento (Caderninho de Caixa):**
   * Resumo do dia: Faturamento, Aluguel/Luz/Água, Gelo derretido, Clientes perdidos, Satisfação, Reputação ganha e Lucro Líquido.
   * Botões `VER OPINIÕES` e `PRÓXIMO DIA`.

---

## 3. Core Loop (Ciclo de Jogo)

1. **Manhã (Planejamento):** Checar clima e Jornal do Bairro, repor estoque, ajustar preços/receitas, ativar marketing e comprar melhorias na árvore.
2. **Tarde/Noite (Operação):** A porta de aço sobe, clientes entram e consomem conforme clima, preço justo e estoque. Em dias de chuva, chegam de guarda-chuva (e fecham sob o Toldo Retrátil, se comprado).
3. **Madrugada (Fechamento):** Apuração de lucro/prejuízo, derretimento de gelo, compra automática (se destravada) e avanço para o próximo dia.

---

## 4. Árvore Incremental (4 Ramos Encadeados)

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

### Ramo 3 — 📺 Móveis & Estrutura (com bifurcação)
| Nó | Pré-requisito | Custo | Efeito |
| :--- | :--- | :---: | :--- |
| **Mesas de Plástico** | Inicial | Grátis | Estrutura inicial na calçada. |
| **Freezer -4°C** | Mesas de Plástico | R$ 180 | Reduz perda de gelo em 50% (aparece no bar). |
| **TV de Futebol** | Mesas de Plástico | R$ 210 | +Movimento e +tolerância ao preço (aparece na parede). |
| **Toldo Retrátil** | Freezer **OU** TV | R$ 260 | Protege os clientes da chuva (fecham o guarda-chuva). |
| **Luzinhas & Madeira** | Toldo Retrátil | R$ 360 | +30% movimento, +satisfação e varal de luzinhas. |

### Ramo 4 — 🧑‍🍳 Equipe & Automação
| Nó | Pré-requisito | Custo | Efeito |
| :--- | :--- | :---: | :--- |
| **Sobrinho no Caixa** | — | R$ 150 | Agiliza o atendimento no balcão em 30%. |
| **Chapeiro** | Sobrinho | R$ 230 | +25% de lucro e velocidade nas porções. |
| **Garçom Mestre** | Chapeiro | R$ 340 | Reduz drasticamente o tempo de espera na fila. |
| **Compra Automática** | Garçom Mestre | R$ 450 | Repõe cerveja e gelo automaticamente todo início de dia. |

---

## 5. Clima, Eventos e Feedback dos Clientes

* **Climas:** `Calorão` (gelo derrete mais rápido, alto movimento), `Sol Agradável`, `Nublado`, `Chuva Fina` (clientes com guarda-chuva; penalidade de movimento se não tiver Toldo Retrátil).
* **Eventos do Bairro:** Dia de Jogo do Brasil, Sexta-feira de pagamento, Calorão histórico, Frente fria, Cachorro Caramelo na porta, Domingo tranquilo.
* **Pensamentos (Estilo *RollerCoaster Tycoon*):** Frases dinâmicas geradas conforme o estado real do bar (preço caro, falta de gelo/estoque, chuva com ou sem toldo, TV de futebol, cerveja trincando no freezer, coxinha quentinha da estufa, Cachorro Caramelo).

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
1. Desbloqueio de novas fachadas (Fase 2: *Boteco da Esquina*, Fase 3: *Pé-Sujo de Respeito*, Fase 4: *Bar de Drinks & Petiscaria*, Fase 5: *Império da Boemia*).
2. Efeitos sonoros leves (tilintar de copos, chuva ambiente, moeda no caixa).
3. Mais eventos aleatórios (fiscalização da prefeitura, falta de luz na rua, samba ao vivo).
4. Substituição/integração opcional dos SVGs por sprites PNG recortados em aquarela minimalista.
---

## 8. Novos Ramos de Pesquisa (em definição)

Ramos novos da árvore incremental, em pesquisa — efeitos e custos detalhados ainda a definir, salvo onde indicado.

### Ramo 5 — 🎱 Entretenimento
| Nó | Efeito |
| :--- | :--- |
| **Sinuca** | Gera renda por hora. |
| **Caixa de Som** | Faz os clientes ficarem no bar consumindo mais; requer mesa e cadeira. |
| **Show ao Vivo** | Evolução do ramo de Entretenimento. |

### Ramo 6 — 🧑‍💼 Funcionários
| Nó | Efeito |
| :--- | :--- |
| **Garçom** | A definir. |
| **Faxineiro** | A definir. |

### Ramo 7 — 🎨 Decorações
* Itens de decoração para o bar — a definir.
