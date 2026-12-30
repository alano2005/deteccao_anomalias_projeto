# Detecção de Fraude em Transações de Cartão de Crédito #

---

## 1. O Problema e Por que o Desbalanceamento Muda a Avaliação

O conjunto de dados analisado reúne ***284.807 transações reais*** de cartão de crédito, sem valores nulos, sendo 284.315 operações legítimas e apenas 492 fraudulentas. A base traz 28 variáveis numéricas, além do valor gasto e tempo decorrido desde a primeira compra

A grande dificuldade desse problema é o desbalanceamento extremo entre as classes:

O grande problema é justamente esse desbalanceamento entre as classes.

|    Tipo de Transação    | Quantidade | Participação na Base |
|         :---:           |    :---:   |         :---:        |
|   Transações normais    |   284.315  |        99,83%        |
| Transações fraudulentas |     492    |        0,17%         |

### Por que a acurácia não serve aqui?

Imagine um sistema preguiçoso que simplesmente aprova todas as compras e diz que nenhuma delas é fraude. Como 99,83% das transações são legítimas, esse sistema teria **99,83% de acurácia**, mas deixaria passar 100% dos golpes.
Isso ficou evidente já no primeiro modelo testado neste projeto (Regressão Logística): ele atingiu **99,91% de acurácia**, mas deixou escapar **56 das 148 fraudes** presentes na base de avaliação, ou seja, quase 4 em cada 10 golpes não foram detectados.
Por esse motivo, em detecção de fraudes, abandonamos a acurácia geral e avaliamos o modelo exclusivamente pelo seu desempenho na classe de fraude, observando quatro indicadores principais:

- **Recall (Sensibilidade):** responde à pergunta *"de todas as fraudes que realmente aconteceram, quantas o modelo encontrou?"*. É a métrica central para estancar perdas financeiras.
- **Precisão:** responde à pergunta *"de tudo que o modelo bloqueou como suspeito, quantos casos eram fraude de verdade?"*. Ela controla os alarmes falsos que incomodam clientes honestos.
- **F1-Score:** combina Recall e Precisão em um único número, medindo o equilíbrio real entre segurança e atrito com o cliente.
- **Curva Precision-Recall (PR-AUC):** é o gráfico mais confiável para bases desbalanceadas. Enquanto a curva ROC pode parecer otimista demais por causa da enorme quantidade de compras normais acertadas, a curva Precision-Recall foca diretamente na classe rara e expõe rapidamente quando um modelo gera muitos alarmes falsos.

---

## 2. O que Foi Feito na Preparação dos Dados

Antes de treinar qualquer algoritmo, os dados passaram por uma etapa cuidadosa de organização e tratamento para garantir que o aprendizado fosse justo e fiel ao mundo real:

- **Leitura direta pela internet:** a base é carregada automaticamente pelo link oficial do conjunto de dados, sem precisar baixar nem subir o arquivo no repositório (já que ele ultrapassa o limite de 100 MB do GitHub).
- **Ajuste da escala de valores:** compras de cartão têm muitos valores pequenos e poucos valores muito altos. Aplicamos uma transformação logarítmica sobre o valor da transação para suavizar essa diferença extrema sem perder registros de valor zerado.
- **Criação de variável de horário:** a partir do tempo corrido das compras, criamos uma coluna representando a hora aproximada do dia, permitindo que os modelos também considerem padrões temporais.
- **Divisão estratificada entre treino e teste:** separamos 70% dos dados para o modelo estudar (199.364 transações, com 344 fraudes) e reservamos 30% para a prova final (85.443 transações, com 148 fraudes). A divisão estratificada garantiu que a raridade exata de 0,17% de fraudes fosse preservada nos dois grupos.
- **Padronização sem vazamento de dados:** para evitar que variáveis com números muito grandes dominassem o aprendizado dos algoritmos mais sensíveis à escala, padronizamos os dados ajustando a régua **apenas sobre o conjunto de treino**, sem nunca consultar informações do conjunto de teste.
- **Balanceamento restrito ao treino:** nos experimentos com técnicas de balanceamento (redução da classe normal via Undersampling e geração de exemplos sintéticos de fraude via SMOTE), a base de teste foi mantida 100% original. Assim, todos os modelos foram avaliados sob as condições reais de raridade de uma fraude.

---

## 3. Comparação entre os Modelos

Todos os modelos foram avaliados sobre o mesmo conjunto de teste, que contém **148 fraudes reais** em meio a **85.295 compras legítimas**. A tabela abaixo compara os resultados na classe de fraude, do maior para o menor Recall:

| Modelo                                        | Recall (Fraude) | Precisão (Fraude) | F1-Score (Fraude) | Fraudes Encontradas | Alarmes Falsos |
| :-------------------------------------------: | :-------------: | :---------------: | :---------------: | :-----------------: | :------------: |
| **Regressão Logística + SMOTE**               | **87,16%**      | 6,01%             | 11,25%            | 129 de 148          | 2.017 |
| **Regressão Logística + Undersampling**       | 86,49%          | 7,17%             | 13,24%            | 128 de 148          | 1.657 |
| **Pipeline Random Forest (Limiar 0,3)**       | 81,76%          | 70,35%            | 75,62%            | **121 de 148**      | 51    |
| **XGBoost Otimizado (GridSearch)**            | 80,41%          | 76,28%            | 78,29%            | 119 de 148          | 37    |
| **XGBoost Padrão**                            | 77,70%          | **92,74%**        | **84,56%**        | 115 de 148          | **9** |
| **Random Forest Balanceado**                  | 76,35%          | 84,96%            | 80,43%            | 113 de 148          | 20    |
| **Pipeline Regressão Logística (Limiar 0,3)** | 64,86%          | 78,69%            | 71,11%            | 96 de 148           | 26    |
| **Regressão Logística (Baseline)**            | 62,16%          | 83,64%            | 71,32%            | 92 de 148           | 18    |

### Conclusões?

- **O custo oculto do balanceamento forçado (SMOTE e Undersampling):** ambos colocaram a Regressão Logística no topo do Recall (mais de 86%), mas tornaram o modelo impraticável para um banco real. Para pegar 128 ou 129 fraudes, eles bloquearam entre 1.657 e 2.017 compras honestas, mais de 92% dos alertas eram falsos. Além disso, o Undersampling alcançou a maior pontuação na curva ROC (0,9728) e a pior na curva Precision-Recall (0,4644), comprovando na prática por que a curva ROC pode enganar em problemas desbalanceados.
- **A superioridade dos modelos baseados em árvores:** tanto o Random Forest quanto o XGBoost lidaram muito melhor com a raridade das fraudes apenas aumentando o peso dado aos erros na classe fraudulenta, sem precisar descartar compras legítimas nem inventar dados artificiais.
- **A escolha entre dois perfis vencedores no XGBoost:**
  - O **XGBoost Padrão** entregou o melhor equilíbrio geral, com **F1-Score de 84,56%**, maior área na curva Precision-Recall (**0,8372**) e uma precisão altíssima de **92,74%** (bloqueou apenas 9 clientes legítimos em mais de 85 mil transações).
  - Ao ajustar os hiperparâmetros do XGBoost com busca em grade (GridSearch) priorizando o Recall, o modelo otimizado passou a capturar **80,41% das fraudes** (subindo de 115 para 119 golpes detectados), mantendo uma precisão saudável de **76,28%** (37 alarmes falsos).

---

## 4. Limiar de Decisão Reuzido e análise SHAP 

### Por que baixar o limiar de decisão para 0,3?

Os modelos de classificação calculam a probabilidade de cada transação ser fraudulenta. Por padrão, o alerta só dispara quando essa chance chega a **50% (limiar 0,5)**. Em fraudes financeiras, esperar ter tanta certeza costuma custar caro, pois golpes mais sutis passam despercebidos.
Ao reunir a padronização e o modelo em um fluxo único (Pipeline) e reduzir o ponto de corte para **30% (limiar 0,3)**, o sistema passou a ser mais rigoroso na detecção:

- Na **Regressão Logística**, o Recall subiu de **62,16% para 64,86%** e a área da curva Precision-Recall melhorou de **0,6690 para 0,7091**.
- No **Random Forest**, o salto foi ainda mais expressivo: o Recall passou de **76,35% para 81,76%**, capturando **121 das 148 fraudes** com apenas 51 alarmes falsos. Entre todos os modelos viáveis para produção, esse foi o que atingiu a maior taxa de detecção de fraudes.

### O que a análise com SHAP revelou?

No setor financeiro, bloquear uma transação não é o suficiente, é preciso explicar por que o algoritmo tomou aquela decisão. Para abrir essa "caixa-preta", analisamos o XGBoost Otimizado usando a importância das variáveis e a biblioteca SHAP, em dois níveis:

- **Visão global (o que mais pesa no geral):** o valor isolado da compra não é suficiente para separar uma fraude de uma compra comum, algo que já aparecia na análise exploratória inicial, onde muitas fraudes tinham valores baixos ou moderados. O que realmente guia as decisões do modelo são as variáveis comportamentais transformadas por PCA. A visualização de distribuição do SHAP mostrou ainda a *direção* desse peso: valores extremos (muito negativos ou muito positivos, dependendo da componente analisada) empurram fortemente a previsão em direção ao alerta de fraude.
- **Visão individual (o porquê de um bloqueio específico):** selecionamos uma transação classificada como fraude pelo modelo e decompusemos sua pontuação passo a passo. O gráfico individual mostra o ponto de partida médio do modelo (naturalmente inclinado para "compra normal", já que fraudes são raras) e destaca exatamente quais variáveis somaram pontos de suspeita até fazer o alerta disparar, e quais tentaram puxar a transação de volta para a normalidade.

---

## 5. Mudanças em relação a Expert

Seguindo a estrutura proposta nas aulas como base, este projeto incorporou evoluções importantes para aproximá-lo de um fluxo profissional:

- **Proteção contra vazamento de dados:** toda padronização foi feita somente após a separação entre treino e teste (e encapsulada em Pipelines), evitando que estatísticas da base de avaliação influenciassem o treino.
- **Comparação prática de balanceamento:** além da explicação conceitual, testamos lado a lado o Undersampling e o SMOTE aplicados apenas no treino, comprovando em números o impacto de cada um sobre o Recall e os alarmes falsos.
- **Expansão do Pipeline com limiar 0,3 para o Random Forest:** aplicamos o ajuste de limiar não só à Regressão Logística, mas também ao Random Forest, o que gerou o melhor Recall entre os modelos equilibrados (81,76%).
- **Nova variável de comportamento temporal:** criamos a variável de hora aproximada da transação a partir da coluna de tempo.
- **Otimização ampliada e atualizada do XGBoost:** incluímos a taxa de aprendizado na busca de hiperparâmetros (junto à profundidade e quantidade de árvores), atualizamos parâmetros antigos da biblioteca e aceleramos o treinamento com o método de histogramas.
- **Avaliação padronizada e visualizações mais claras:** organizamos o código em funções reutilizáveis para gerar, para todos os modelos, relatório de classificação, matriz de confusão e área da curva Precision-Recall, além de uma tabela comparativa final e um gráfico sobrepondo as curvas dos principais algoritmos.
- **Explicabilidade em profundidade:** adicionamos os nomes reais das variáveis no gráfico de importância e expandimos a análise com SHAP para incluir tanto a direção do impacto de cada variável quanto a explicação individual de uma compra detectada como fraude.
