# IAS – Contexto do projeto e registo de decisões

*Inteligência Artificial e Sociedade 2026/2027 · Projeto individual · Docente: Miriam Seoane Santos*

*Última atualização: 24/12/2026*

## 1. Estado atual

- **Proposta aprovada** pela professora (resposta “YES” na folha partilhada).
- **Condição da professora:** não misturar o missing data “real” com o “gerado”. Passam a ser duas análises separadas (secção 3).
- **Exploração dos dados concluída** (`EDA/survey_exploration.ipynb`).
- **Prazo de entrega:** 5 de janeiro. Não há extensões; entregas até 4 dias depois têm 7,5% de penalização por dia.
- **Entregáveis:** relatório (máx. 6 páginas, referências incluídas, apêndices não contam, template ACM) e experiências reprodutíveis (zip no Moodle ou repositório GitHub com README).

## 2. Tema e pergunta

**Título:** Who Doesn’t Tell Their Salary? How Missing Pay Data and Imputation Shape the Measured Gender Pay Gap

**Ideia central:** o salário é uma das perguntas de inquérito mais sensíveis e mais omitidas, e quem a omite provavelmente não é uma amostra aleatória. O projeto estuda como o salário em falta e a forma como é imputado alteram a diferença salarial de género que um analista acaba por medir.

**Dados:** Stack Overflow Annual Developer Survey, edições de 2018 a 2022, tratadas como datasets separados. O salário é opcional: nos EUA, entre quem trabalha a tempo inteiro, falta em cerca de 17% a 28% das respostas, conforme o ano.

**Ligação ao curso:** missing data (módulo 5), bias e fairness, data-centric AI.

## 3. Estrutura do estudo: duas análises separadas

### Análise 1 – Exploratória (missing “real”)

**Pergunta:** o salário em falta nos dados reais relaciona-se com o género ou com outras variáveis (país, experiência, função, idade, escolaridade)?

- Taxas de missing por grupo, indicador de missing como variável-resposta (por exemplo, regressão logística), visualizações (missingno, mapas de calor).
- Apenas **indícios** de MAR ou MNAR: o mecanismo não é identificável só com os dados.
- **Não imputar** nesta análise e **não usar** os resultados dela como “verdade” para a análise 2.

### Análise 2 – Empírica (missing “gerado”)

**Pergunta:** quando se geram salários em falta de forma controlada e se imputam, quanto se afasta a diferença salarial estimada da real?

- Partir só dos respondentes que **reportaram** salário, onde a diferença “verdadeira” é conhecida.
- Remover salários com mecanismos controlados: MCAR, MAR (dependente de género e experiência) e MNAR (quem ganha mais omite mais, opcionalmente de forma diferente por género), a várias percentagens (por exemplo, em passos de 10%).
- Imputar com média, KNN e MICE.
- **Medir:** erro de estimação da diferença (bruta, com medianas, e ajustada por regressão) e erro de imputação por género (NMAE e distância KS).
- Fixar splits, máscaras e seeds: só muda o mecanismo, a taxa e o imputer. Repetir com várias seeds.
- **Hipótese (a testar, não assumida):** a imputação simples encolhe a diferença medida, mais ainda sob MNAR.

A análise 1 pode, no máximo, **motivar** a escolha de variáveis ou cenários na análise 2, mas isso deve ficar declarado como motivação e não como validação. Os resultados das duas análises ficam em secções e tabelas separadas.

## 4. Cuidados a ter

### Desenho e rigor

1. **Não misturar** missing real e gerado (instrução da professora).
2. **Evitar circularidade:** a pergunta é o erro de estimar uma estatística conhecida, não “descobrir” o missing que se injetou.
3. **A “verdade” é do subconjunto:** a diferença “real” é a dos respondentes que reportaram salário, não a da população. Dizê-lo claramente.
4. **Controlo total:** mesmas máscaras e seeds em todas as condições; só varia o fator em estudo. Reportar a variabilidade entre seeds.
5. **Definir cedo a “diferença”:** bruta (mediana) e ajustada (regressão com experiência, país, função…).
6. **Decidir se o género entra como variável no imputer.** Isto muda os resultados e tem de ficar explícito.

### Dados

7. **Colunas e categorias mudam de ano para ano:** harmonizar antes de comparar.
8. **Moeda e país:** restringir a um ou dois países ou normalizar por país, para o género não ficar confundido com o país.
9. **Outliers e salários extremos:** definir uma regra e aplicá-la igual a todos.
10. **Género:** o grupo “outro” é muito pequeno; comparar só mulheres e homens e explicar a limitação. Atenção aos valores com várias respostas (separados por “;”).
11. **Amostra autosselecionada de programadores:** não generalizar para o mercado de trabalho.

### Escrita e entrega

12. **Relatório:** 6 páginas incluindo referências; template ACM sem alterar margens, espaçamentos ou tipo de letra; retirar `anonymous,review` do `\documentclass`.
13. **Secções obrigatórias:** Ethics and Privacy Statement e, se usar LLMs, Acknowledgements a indicar como (conforme as FAQ).
14. **Apêndices:** só material de suporte; o trabalho dentro das 6 páginas tem de se sustentar sozinho.
15. **Reprodutibilidade:** notebook ou projeto .py, README com os passos, seeds fixas. Se os ficheiros passarem os 100 MB, entregar o PDF com um link.
16. **Citar tudo:** dados, código, ferramentas.
17. **Linguagem:** evitar frases longas, enchimento e expressões vagas; a professora nota a diferença.

**Critérios de avaliação:** criatividade e definição do problema (3), qualidade das experiências (7), reflexões e insights (7), clareza e organização (2), bibliografia (1).

## 5. Ferramentas e material de base

- **Módulo 5 e tutorial T05:** mdatagen (gerar missing MCAR, MAR e MNAR), missingno (visualização), SimpleImputer, KNNImputer e IterativeImputer (scikit-learn), fancyimpute.
- **Métricas de imputação do módulo 5:** exatidão preditiva (NMAE, RMSE), exatidão distribucional (distância KS), erro de classificação (não aplicável aqui).
- **Referências do módulo 5:**
  - Santos et al. (2019), Generating Synthetic Missing Data: A Review by Missing Mechanism, IEEE Access.
  - García-Laencina et al. (2010), Pattern Classification with Missing Data: A review.
  - Lin e Tsai (2019), Missing Data Imputation: a review and analysis of the literature.
  - Santos et al. (2022), The impact of heterogeneous distance functions on missing data imputation and classification performance.

## 6. Pontos em aberto

- Definição final da diferença salarial (bruta e ajustada) e variáveis do ajuste.
- Variáveis usadas pelos imputers e se o género entra.
- Taxas de missing e número de seeds.
- Parâmetros dos mecanismos MAR e MNAR.
- Língua da entrega (confirmar se tem de ser em inglês).
- Alternativa guardada, se for preciso: sub-representação de mulheres em dados clínicos (doença cardíaca) e efeito da imputação.

## 7. Registo de decisões

*Acrescentar sempre a data e o que foi decidido nesse dia.*

### Início de dezembro de 2026

- Ideia de explicações × dados sintéticos (privacidade) posta de parte por sobreposição com projetos de colegas. Ideia de unlearning descartada por ser computacionalmente pesada.
- Escolhido o tema do salário e do missing data. Proposta preenchida na folha partilhada.

### 23/12/2026

- A professora aprovou a proposta (“YES”).
- Decidido separar o estudo em duas análises independentes: exploratória (missing real) e empírica (missing gerado).
- Criado este documento de contexto. Faltam 13 dias para a entrega.

### 24/12/2026

**Edições**

| Edições | Decisão | Motivo |
|---|---|---|
| 2015–2016 | Excluídas sem exploração | Salário recolhido por intervalos |
| 2017 | Explorada, excluída | Salário máximo de 197 000 USD nos EUA (sugere corte no topo) e salário em falta em mais de 55% das mulheres e dos homens |
| 2018–2022 | Incluídas, analisadas em separado | Género, salário anual em USD e identificação do trabalho a tempo inteiro |
| 2023–2025 | Excluídas sem exploração | Sem pergunta de género |
| 2026 | Explorada, excluída | Não distingue emprego principal a tempo inteiro de parcial |

**População e filtros**

- Trabalho a tempo inteiro por conta de outrem.
- Análise 1: EUA, Reino Unido, Alemanha, Índia e Canadá (os países com mais mulheres com salário), mantendo as linhas sem salário.
- Análise 2: só EUA, mulheres e homens, salários entre 10 000 e 500 000 USD.
- Sensibilidade: repetir a análise 2 com máximo de 1 000 000 USD.
- A regra de outliers remove 3,8% a 10,1% dos salários, quase todos pelo limite superior, e proporcionalmente mais homens.

Faltam 12 dias para a entrega.