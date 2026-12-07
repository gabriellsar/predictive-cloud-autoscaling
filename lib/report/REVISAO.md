# Revisão final do relatório do PF I: acompanhamento

> Arquivo vivo. Garante que cada crítica e cada pergunta provável da banca tenha resposta em um lugar definido do texto, e que o texto caiba no limite.

## 0. Regras da entrega

| Item | Valor |
|---|---|
| Entrega | **Versão final do relatório do PF I, usada para a nota** |
| Limite | **20 páginas de conteúdo** (Introdução → Cronogramas; sem pré-textuais, referências e apêndices) |
| Título | Fixo: *Alocação preditiva de recursos em nuvem via previsão de carga com Redes Neurais para minimização de custos operacionais* |
| Formato | Template PUC-Rio (Overleaf), roteiro do Manual do Aluno PF I |
| Resumo e *abstract* | No máximo 250 palavras cada, sem citações nem fórmulas, com objetivo, método, resultados e conclusões |
| Data de entrega | **07/12/2026** |

### Roteiro obrigatório do manual (checklist)

- [x] **Introdução:** motivação, definição do problema, justificativa (relevância + ausência de solução satisfatória)
- [x] **Situação Atual:** terminologia, soluções existentes com crítica e limitações, tecnologia utilizada
- [x] **Objetivos:** solução proposta, objetivos específicos, escopo, usuários/situações apoiadas, avanços, itens apresentados à banca
- [x] **Revisão do Plano de Ação:** o que estava na proposta, o que foi feito, diferenças, dificuldades, soluções, pendências para o PF II
- [x] **Cronogramas:** PF I **planejado** e **real**, e PF II ligado às atividades do plano de ação
- [ ] **Referências** em ABNT, ordem alfabética

## 1. Orçamento de páginas

Estado atual (todos os capítulos escritos): corpo nas pp. 8–27 (**20 páginas, no limite**). O Cap. 4 ocupa pp. 22–26, e a p. 26 tem só ~10 linhas. Qualquer acréscimo (ex.: linhas do D2) exige corte. Primeiro corte sugerido: a Figura 4.1 (barras de custo), que repete os números da Tabela 4.2 (~0,4 p).

| Capítulo | Antes | Agora | Observação |
|---|---:|---:|---|
| 1 Introdução | 2 | 2 | pp. 8–9 |
| 2 Situação Atual | 7 | 6 | pp. 10–15 (última pela metade) |
| 3 Objetivos | 5 | 6 | pp. 16–21, com +Dados e 2 figuras novas |
| 4 Revisão do Plano | 4 | 5 | pp. 22–26 (última com ~10 linhas), com +4.4, 4.5 e a Figura 4.2 |
| 5 Cronogramas | 1 | 1 | p. 27, sem folga |
| **Total do corpo** | **19** | **20** | **no limite** |

## 2. Críticas recebidas e problemas de clareza

| ID | Crítica / problema | Resposta curta | Onde |
|---|---|---|---|
| C1 | "Uma única máquina; o modelo não generaliza" | São 4.023 máquinas somadas, mas é **uma série**. O que precisa generalizar é a **conclusão**, não o modelo treinado → 8 células do Google como réplicas + várias janelas | 3.2, 3.4 (QP4), 4.4 |
| C2 | "Poucos dados → premissas erradas?" | A pergunta não fica errada; ficam frágeis 3 premissas: validação representa o teste, GRU com 1.382 pontos, diferenças pequenas serem reais | 4.4 |
| C3 | "Se tudo é cíclico, prever é fácil" | Sazonal ingênuo é o **pior** (RMSE 361 × 168 do ingênuo); ACF em 1 dia ≈ 0,5; melhor previsor 29% acima do oráculo; "previsão simples basta" também é uma resposta válida | 3.2, 4.3 |
| C4 | "Tratar a demanda como uma unidade esconde nuances" | A decisão é n_t de um pool agregado; prever por máquina é outro problema (posicionamento, fora do escopo). Premissa de capacidade intercambiável vira ameaça de construto | 1.2, 3.2, 3.4, 4.4 |
| P1 | Dados espalhados (Caps. 2 e 4) → origem do mal-entendido C1 | Seção própria de Dados | 3.2 |
| P2 | Pergunta central aparece tarde | Pergunta em uma frase antes da equação | 1.2 |
| P3 | Parágrafos densos, ressalvas no meio | Afirmação primeiro, ressalvas no fim ou em 4.4 | Caps. 2 e 3 |
| P4 | Achado central escondido ("o ganho vem da elasticidade") | Resultados organizados em achados numerados | 4.3 |

## 3. Matriz de blindagem: perguntas prováveis da banca

| # | Pergunta | Seção | Evidência |
|---|---|---|---|
| B1 | É uma única máquina? | 3.2 | 4.023 máquinas, 8 dias, amostragem ~10 s |
| B2 | O resultado generaliza? | 3.4, 4.4 | QP4 com 8 células do Google; conclusão × modelo |
| B3 | Os dados bastam? | 4.4 | Teste com 462 intervalos (1 intervalo = 0,22 p.p. de V); viés do sazonal ingênuo +96 → −166 entre validação e teste |
| B4 | Se é cíclico, por que prever? | 3.2, 4.3 | Sazonal ingênuo pior; ACF ≈ 0,5; 29% acima do oráculo; margens de 28% a 42% |
| B5 | O agregado esconde algo? | 1.2, 3.2, 4.4 | Decisão agregada; capacidade intercambiável; composição online × batch citada como limitação (não entra no PF II) |
| B6 | Por que uma GRU simples? | 2.2, 3.5 | O foco é a comparação controlada, não a arquitetura |
| B7 | Por que margem fixa, e não quantil? | 2.3, 3.6 | Isola o previsor; quantil opcional no PF II |
| B8 | Por que simulador próprio, e não CloudSim? | 4.1 | Decisão agregada; testes; CloudSim como validação opcional |
| B9 | O SLA é real? | 2.1 | Aproximação por utilização, como na literatura |
| B10 | Menor erro implica menor custo? | 3.4 (QP2), 4.3 | GRU com RMSE 3% maior que o ARIMA e mais barata em ε = 1% |
| B11 | Por que L = 2 reduz a vantagem da previsão? | 4.3 | Hipóteses: erro maior com h = 2; janela de estabilização da reativa |

## 4. Fio condutor: QP → OE → evidência no PF I → atividade no PF II

| QP | OE | Evidência no PF I (4.3) | Atividade no PF II (5.2) | OK |
|---|---|---|---|---|
| QP1 previsão neural × tradicional | OE5 | A2 | Experimentos finais | [x] |
| QP2 erro × custo | OE6 | A3 | Experimentos finais | [x] |
| QP3 preditiva × reativa, efeito de L | OE5, OE7 | A2, L = 2 | Sensibilidade a L | [x] |
| QP4 replicação | OE9 | — | Replicação nas 8 células do Google | [x] |
| QP5 memória | OE4 | — | Incorporação da memória | [x] |

## 5. Tópicos por seção (rascunho para construirmos juntos)

Legenda de status: ⬜ a discutir · 🟨 tópicos fechados · 🟦 escrito em LaTeX · ✅ revisado

### Resumo / *Abstract* 🟦
- Escrito em `main.tex` (PT 248 palavras, EN 230)
- Objetivo: a pergunta em uma frase
- Método: política fixa e só o previsor muda; 6 previsores; simulador; rastro Alibaba 2018 agregado (4.023 máquinas)
- Resultado preliminar: elasticidade reduz 24–36% do custo frente ao estático; a previsão acrescenta pouco sobre a reativa neste rastro; ordem por erro ≠ ordem por custo
- PF II: 8 células do Google, várias janelas e sementes, memória
- **Liga com:** 1.2 (pergunta), 4.3 (achados)

### 1 Introdução (2 p) 🟦
- Escrito; ocupa 2 p (8–9). Cita `sec:dados` (criar em 3.2) e `sec:resultados-preliminares`
- **1.1 Motivação:** o provedor decide capacidade; super × subprovisionamento; a reativa chega atrasada; a preditiva antecipa, mas herda o erro da previsão. *(manter, enxugar)*
- **1.2 Definição do problema:** **primeira frase = a pergunta**; depois a formulação (eq. do problema); dizer já que a decisão é a capacidade **agregada** de um pool de instâncias iguais, por isso o alvo é a demanda total do cluster (antecipa C4)
- **1.3 Justificativa:** relevância econômica; lacuna em uma frase (→ 2.4); uma frase sobre por que a pergunta não é trivial mesmo com carga periódica (→ 3.2, antecipa C3)
- **1.4 Organização:** atualizar com as seções novas

### 2 Situação Atual (7 → 5,5 p) 🟦
- Escrito; pp. 10–15 (última meio cheia). Notação unificada em d_t; sazonal ingênuo como teste do "só ciclo"; lacuna destacada; tabela de tecnologias → Apêndice B
- **2.1 Conceitos:** quebrar o parágrafo denso; definir só o que é usado depois (série, h, τ, L); unificar y_t e d_t; rastros públicos em uma frase (detalhe → 3.2); SLA condensado em um parágrafo (SLI/SLO/SLA → aproximação adotada); reativo × preditivo e a assimetria entre erro e custo (base da QP2)
- **2.2 Previsão:** estatísticos, recorrentes e incerteza, com limitações enxutas; uma frase sobre o papel dos métodos simples como teste de "a carga é só ciclo?" (liga C3)
- **2.3 Alocação:** reativas (HPA), guiada por previsão (margem), RL fora do escopo em uma frase
- **2.4 Comparativo e lacuna:** manter a tabela; lacuna em uma frase destacada; Rossi et al. (transferência se degrada entre provedores) motiva a replicação
- **2.5 Tecnologias:** parágrafo curto; tabela → apêndice? (D4)

### 3 Objetivos do trabalho (5 → 5,5 p) 🟦 (exceto 3.6, mantido como estava)
- Escrito; pp. 16–21. Nota de rodapé HPA ≡ ingênuo; tabela de parâmetros → Apêndice B; figura da série veio do Cap. 4; ACF e CPU × memória → Apêndice C (novo)
- Rodada 2: 3.1 e 3.2 em prosa contínua, sem tópicos em negrito; figuras novas 3.2 (linha do tempo da decisão, L) e 3.3 (protocolo PF I × PF II); arquitetura com "Previsores" destacado como único componente que varia
- 3.4 virou "Questões de pesquisa e objetivos específicos": sem parágrafo de objetivo geral (já está em 1.2 e 3.1); escopo reduzido às exclusões ainda não citadas
- "Usuários e situações apoiadas" (exigido pelo manual) virou o último parágrafo de 3.1
- Saíram de 3.2 e vão para 4.4: memória perto do total (78–94%) e teto de 100% da utilização
- OE9 e QP4: oito células do Google como réplicas (D2)
- **3.1 Solução proposta:** primeira frase = o princípio "política fixa, só o previsor muda"; figura da arquitetura; observação HPA ≡ ingênuo com margem → nota; tabela de parâmetros → Apêndice B (D4)
- **3.2 Dados e caracterização da série [NOVA, ~1,5 p]:**
  - o rastro: Alibaba 2018, 4.023 máquinas, 8 dias, amostragem ~10 s
  - como vira série: soma de todas as máquinas, 5 min, máquinas equivalentes, cobertura e lacunas (figura da série vem do Cap. 4 para cá)
  - por que o agregado: a decisão é n_t do pool; por máquina é posicionamento (fora do escopo)
  - premissa: capacidade intercambiável
  - o que a série mostra: ciclo diário + pico diário + ruído; ACF em 1 dia ≈ 0,5; o ciclo explica a forma geral, não as oscilações de 5–30 min que importam para L
  - o que a agregação esconde: composição online × batch, heterogeneidade entre máquinas
  - **Liga com:** C1, C3, C4, B1, B4, B5
- **3.3 Métricas:** manter, enxugar
- **3.4 Objetivos e escopo:** QP4 reescrita para "8 células do Google como réplicas"; QP6? (D2); tabela de OEs; critério estatístico (bootstrap + Holm, Diebold-Mariano); escopo explicita agregado + capacidade intercambiável
- **3.5 Avanços:** manter os 4 itens, enxugar
- **3.6 Itens apresentados à banca:** manter

### 4 Revisão do Plano de Ação (4 → 5 p) 🟦
- Escrito; pp. 22–26. Prosa contínua, achados como parágrafos ("O primeiro achado..."). 4.1 abre com o que a proposta previa e as duas diferenças (Python × CloudSim; Google no PF II). 4.4 em quatro parágrafos (externa, interna, construto, conclusão), com a memória e o teto de 100%. 4.5 curta, ligada à Tabela 5.2
- Figura 4.2 (4b) com espaço reservado: aparece sozinha quando `policies_operating_point.png` estiver em `lib/report/figures/` (usa `\IfFileExists`)
- Compromisso escrito em 4.4: o PF II reporta os resultados também só com processador, para separar o efeito da memória → **confirmar**
- **4.1 Proposta × realizado:** explicitar o que estava na proposta e o que mudou (CloudSim → simulador próprio, e por quê)
- **4.2 Dificuldades:** manter (Holt-Winters, ponto flutuante, tamanho do teste)
- **Figura 4b (aprovada):** políticas no ponto de operação de ε = 1% (estática, reativa, preditiva com GRU), 24 h em torno do pico do teste, rótulos em português. Código pronto em `src/tcc/sim/figures.py` (`plot_policies_at_operating_point`), chamado por `make sim` → `results/figures/policies_operating_point.png`. Precisa rodar na máquina do Gabriel (o rastro não baixa aqui). Entra no Cap. 4 quando ele for reescrito; espaço a pagar com D5 e/ou Tab. U/O/A no apêndice
- **4.3 Resultados preliminares, em achados:**
  - A1: a elasticidade reduz 24–36% do custo frente ao estático
  - A2: neste rastro, a previsão acrescenta pouco sobre a reativa (1,7% em ε = 5%); ligar à regularidade da série (3.2); enquadrar como achado e motivação do PF II
  - A3: a ordem por erro ≠ a ordem por custo (QP2)
  - A4: o sazonal ingênuo é o pior → a carga não é só ciclo (C3)
  - L = 2 contraria a motivação; hipóteses
  - tabelas de L = 2 → apêndice? (D5)
- **4.4 Ameaças à validade e tratamento no PF II [NOVA, ~0,75 p]:**
  - externa: uma série, um cluster, 8 dias → 8 células do Google, várias janelas
  - interna: margem calibrada em 460 pontos; uma semente → origem móvel, sementes, bootstrap + Holm
  - construto: demanda extrapolada, teto de 100%, SLA por utilização, capacidade intercambiável
  - dados: memória entre 78% e 94% do total e pouco correlacionada com o processador (Figura C.2) → risco para OE4/QP5
  - conclusão: diferenças pequenas podem ser ruído
- **4.5 Pendências para o PF II:** lista ligada aos OEs (→ 5.2)

### 5 Cronogramas (1 p) 🟦
- Escrito; ocupa 1 p (26), sem folga: as linhas de D2 vão exigir cortar texto. Cita `sec:dados` e `sec:ameacas` (criar em 3.2 e 4.4)
- Coluna *Planejado*: meses da proposta (ago./set.) e plano do protótipo de 14/10 (entrega 10/11) → **confirmar com a proposta entregue**
- **5.1 PF I:** separar **planejado** (proposta) × **real** (exigido pelo manual); corrigir datas (o período não acabou em novembro; a entrega prevista "22/11" está desatualizada)
- **5.2 PF II:** incluir o que D2 decidir; toda atividade com OE

### Apêndices 🟦 (parcial)
- A: erro por horizonte (mantido)
- B: "Parâmetros e ferramentas do protótipo": tabela principal de parâmetros + parâmetros dos previsores + tecnologias
- C: "Caracterização complementar dos dados" (novo): ACF e CPU × memória
- D: "Resultados complementares" (novo): pontos de operação com L = 2 e Tab. U/O/A

## 6. Decisões pendentes

| ID | Decisão | Recomendação | Decidido |
|---|---|---|---|
| D1 | O que conta nas 20 páginas? | Só o conteúdo (Introdução → Cronogramas); hoje 19 | ✅ |
| D2 | Experimentos novos no PF II | Só (a): as 8 células do Google como réplicas, dentro do OE9. (b) nível de agregação e (c) online × batch não entram | ✅ (aplicado em QP4, OE9, 3.2, 4.4, 4.5, 5.2 e resumo) |
| D3 | A figura da ACF entra no texto? | Só o número no texto, figura no Apêndice C | ✅ (aplicado com o Cap. 3) |
| D4 | Tabelas de tecnologias e de parâmetros para os apêndices? | Ambas no Apêndice B | ✅ (aplicado com os Caps. 2 e 3) |
| D5 | L = 2 nas tabelas principais ou no apêndice? | Apêndice D, com uma frase em 4.3; Tab. U/O/A também no Apêndice D | ✅ (aplicado com o Cap. 4) |
| D6 | Data da entrega final | 07/12/2026 | ✅ (Tabela 5.1 e `\month{Dezembro}`) |

## 6a. O que ainda falta

- [ ] Gerar a Figura 4.2 (`git apply figura-4b.patch` + `make sim`) e copiar o PNG para `lib/report/figures/`
- [ ] Confirmar a coluna *Planejado* da Tabela 5.1 com a proposta entregue
- [ ] Confirmar o compromisso da 4.4 (resultados também só com processador)
- [ ] Passada final: referências (ABNT), sumário, revisão do PDF completo
- [ ] Levar ao Overleaf: todos os `.tex` revisados, `main.tex` (resumos, mês, `\input` dos Apêndices C e D)

## 6b. Inconsistências a corrigir

- [x] Cap. 4.1 diz "concluídas antes do prazo de 31/10/2026" → agora "concluídas em outubro, antes do planejado"
- [x] `main.tex`: `\month{Dezembro}`
- [x] Rótulos `sec:dados` e `sec:ameacas` definidos; nenhuma referência indefinida
- [x] Descrição dos dados saiu do Cap. 4.1 (está em 3.2)
- [ ] O template exige o pacote `nth`, ausente no ambiente de teste (usei um substituto só para compilar; no Overleaf não muda nada)

## 6c. Riscos identificados na escrita

- **Memória domina a alocação (OE4/QP5):** a memória fica entre 78% e 94% do total de máquinas e varia pouco (correlação fraca com o processador, r = 0,21). Com n_t = máximo entre processador e memória, a memória deve definir quase sempre a alocação, que fica quase estática, e a previsão perde peso. Decidir no PF II como tratar (ex.: capacidade separada por recurso, ou relatar o processador como resultado principal)

## 7. Registro de decisões

| Data | Decisão |
|---|---|
| 2026-12-03 | A revisão é para a entrega final do PF I (vale nota); limite de 20 páginas |
| 2026-12-03 | Estrutura do manual mantida; novas seções 3.2 (Dados) e 4.4 (Ameaças à validade) |
| 2026-12-03 | D1: 20 páginas = só conteúdo. Tópicos do Resumo, da Introdução e dos Cronogramas aprovados e escritos em LaTeX |
| 2026-12-03 | Nada vai para o GitHub até o Gabriel pedir; edições só na cópia local |
| 2026-12-03 | Tópicos dos Caps. 2 e 3 aprovados (3.6 fica de fora, sem alteração); escritos em LaTeX |
| 2026-12-03 | Visuais aprovados: 3a (linha do tempo), 3b (protocolo), 3c (arquitetura destacada), 4b (políticas no ponto de operação). 4a não entra |
| 2026-12-03 | 3.2 reescrita em prosa contínua; 3.4 sem objetivo geral nem escopo repetidos |
| 2026-12-03 | Cap. 4 aprovado e escrito; D5 aplicado (Apêndice D) |
| 2026-12-03 | D2 = só (a), 8 células do Google como réplicas; D6 = entrega em 07/12/2026 |

## 8. Ordem de trabalho

1. Fechar os tópicos de cada seção neste arquivo (status 🟨)
2. Escrever capítulo por capítulo em LaTeX, sempre medindo páginas depois de cada um
3. Conferir as seções 3 e 4 deste arquivo (blindagem e fio condutor) depois de cada capítulo
4. Passada final: resumo/abstract, organização do documento, sumário e referências
