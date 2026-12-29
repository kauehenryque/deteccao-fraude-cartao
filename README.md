# deteccao-fraude-cartao
Exercício "Detecção de Anomalias em Transações em Python"
# Detectando fraude em cartão de crédito

## O problema
A base tem 284.807 transações onde 492 são fraude (0,17%). Ou seja, se eu fizesse um "modelo" que aprova tudo, ele teria 99,83% de acurácia e não pegaria nenhuma fraude. Por isso deixei a acurácia de lado e olhei recall, precisão, F1 e a curva de Precisão x Recall da classe de fraude.

Base: https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv (retorado direto pelo link, logo não está no repositório).

## Preparando os dados
- Não tinha valor nulo, mas tinha 1.081 linhas duplicadas. Tirei antes de separar os dados, pra mesma transação não cair no treino e no teste.
- Troquei o `Amount` pelo `log1p(Amount)`.
- Separei 80% pra treino e 20% pra teste com `stratify` (378 fraudes no treino e 95 no teste).
- Na regressão logística e no Random Forest final, o `StandardScaler` vai dentro de um `Pipeline`.

## Comparando os modelos
Validação cruzada no treino (5 partes), com limiar 0,5:

| Modelo | Recall | Precisão | F1 | AP |
|---|---|---|---|---|
| Regressão Logística | 0,913 | 0,058 | 0,110 | 0,74 |
| Random Forest | 0,757 | 0,944 | 0,840 | 0,83 |
| XGBoost | 0,836 | 0,794 | 0,814 | 0,83 |

A regressão logística parece ótima no recall, porém obtive 5.560 alarmes falsos.

## Ajustando o modelo
Utilizei o `GridSearchCV` (3 partes) no Random Forest, mexendo em `max_depth` e `min_samples_leaf`. A combinação 10 e 5 teve o maior recall (0,796 contra 0,751 do padrão), mas isso com limiar 0,5. Ao testar outros limiares, o modelo padrão com 0,1 pegou praticamente a mesma quantidade de fraudes com menos alarme falso.
## Limiar: 0,1
Escolhi usando só o treino (validação cruzada), sem espiar o teste. Deu recall de 0,852, precisão de 0,811 e 75 alarmes falsos.

## Resultado no teste
| Recall | Precisão | F1 | AP | AUC ROC |
|---|---|---|---|---|
| 0,800 | 0,874 | 0,835 | 0,80 | 0,92 |

Pegou 76 das 95 fraudes e só deu 11 alarmes falsos em 56.651 transações normais.

## O que o SHAP mostrou
- `V14`, `V12` e `V4` estão entre as que mais pesam. `V14` e `V12` baixos e `V4` alto puxam pra fraude.
- Numa fraude que o modelo pegou (probabilidade 0,84), o que mais pesou foi `V14`, `V12`, `V17` e `V10`.
- Numa que passou batido (0,07), o `V14` até indicava fraude, mas o `V11` e várias outras variáveis puxaram pro lado normal.
- Como as colunas `V1` a `V28` vêm de PCA, não dá pra saber o que cada uma significa.

Pro SHAP usei as fraudes do teste e mais 500 transações normais, só pra explicar o modelo.
