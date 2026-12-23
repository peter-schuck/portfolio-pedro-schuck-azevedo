# 🧩 Ciência de Dados <Nome da Disciplina>
**Período:** 2026/1  
**Projeto:** Análise Visual e Preditiva de Enchentes no Rio Grande do Sul <Nome do projeto ou atividade principal>  
**Professor(a):** João Luiz Dihl Comba

---

## 🎯 Problema a ser resolvido

Realizar um estudo com base em dados públicos climáticos e fluviométricos para analisar a viabilidade de treinar um modelo para predizer enchentes no RS com três dias de antecedência.

---

## 🏗️ Arquitetura e Tecnologias
Decisões técnicas e a estrutura do sistema:
- Linguagens utilizadas: Python
- Principais bibliotecas empregadas: Pandas, NumPy, Scikit Learn e Altair
- Fontes dos dados: INMET, ANA, IBGE
- Modelos de Classificação testados: Regressão Logística, Random Forest, XGBoost, LightGBM, CatBoost e LSTM
- Métricas de avaliação usadas: F1-score, Average Precision, ROC-AUC, Recall, Precision

---

## 🧱 Boas práticas aplicadas
Práticas de Ciência de Dados seguidas neste projeto:
- Código modularizado e intercalado com comentários explicativos em um Jupyter Notebook
- Análise exploratória dos dados e limpeza feitas inicialmente
- Uso de técnincas de visualização para interpretar e demonstrar os resultados
- Aplicação de métricas para lidar com desbalanceamento extremo entre as classes

---

## 🤝 Soft Skills e Trabalho em Equipe
Reflexão pessoal sobre como contribuiu no projeto:
> - Coletei e tratei os dados referentes ao INMET.
> - Criei um número considerável de features novas para auxiliar nas predições.
> - Testei e refinei os parâmetros de todos os modelos empregados.
> - Pesquisei e fiz uso das principais métricas usadas em contextos similares.

---

## 🧪 Exemplos de Código

```python
class_ratio_hw = (y_train_hw == 0).sum() / max((y_train_hw == 1).sum(), 1)
print(f'Razao de desbalanceamento: {class_ratio_hw:.1f}:1')

# --- 1. XGBoost (Optuna-tuned) ---
print('\nTreinando XGBoost (Optuna-tuned)...')
xgb_hw = XGBClassifier(
    n_estimators=799, max_depth=3, learning_rate=0.0569,
    subsample=0.963, colsample_bytree=0.503,
    reg_alpha=0.0214, reg_lambda=0.0320,
    min_child_weight=16, gamma=4.391,
    scale_pos_weight=class_ratio_hw,
    eval_metric='logloss', random_state=RANDOM_STATE,
    early_stopping_rounds=50
)
xgb_hw.fit(X_train_hw, y_train_hw,
           eval_set=[(X_valid_hw, y_valid_hw)], verbose=False)
print(f'  XGBoost: {xgb_hw.best_iteration} iteracoes')

# --- 2. LightGBM (Optuna-tuned com Focal Loss) ---
print('Treinando LightGBM (Optuna-tuned)...')
lgb_hw = LGBMClassifier(
    n_estimators=568, max_depth=6, learning_rate=0.01118,
    subsample=0.796, colsample_bytree=0.582,
    reg_alpha=0.00484, reg_lambda=0.04266,
    num_leaves=15, min_child_samples=26,
    objective=focal_loss_obj,
    random_state=RANDOM_STATE, verbose=-1, n_jobs=-1
)
lgb_hw.fit(X_train_hw, y_train_hw,
           eval_set=[(X_valid_hw, y_valid_hw)])
print(f'  LightGBM: Focal Loss (gamma=2, alpha=0.25)')

# --- 3. CatBoost (Optuna-tuned) ---
print('Treinando CatBoost (Optuna-tuned)...')
cb_hw = CatBoostClassifier(
    iterations=379, depth=6, learning_rate=0.01232,
    l2_leaf_reg=0.03178, bagging_temperature=3.576,
    random_strength=0.3412, border_count=206,
    scale_pos_weight=class_ratio_hw,
    eval_metric='Logloss', random_seed=RANDOM_STATE,
    early_stopping_rounds=50, verbose=False
)
cb_hw.fit(X_train_hw, y_train_hw, eval_set=(X_valid_hw, y_valid_hw))
print(f'  CatBoost: {cb_hw.best_iteration_} iteracoes')
```

---

## 📄 Documentação
Contida principalmente no Jupyter Notebook em células intercaladas com código e comentários em meio a este, mas também ao longo de uma série de arquivos com visulizações e materiais interativos, todos localizados na pasta desta disciplina.

---

## 📈 Resultados e Aprendizados
- O que funcionou bem
  - Utilização de distintos modelos para comparar o desempenho de suas arquiteturas;
  - Compreensão de resultados por meio das visualizações geradas;
  - Melhoria iterativa dos modelos interpretando as medidas obtidas.
- O que poderia melhorar
  - Obter mais dados de níveis de rios;
  - Integrar dados que indiquem a permeabilidade do solo;
  - Verificar mais a fundo outros tipos de redes neurais além de LSTM.
- Conceitos mais aplicados da disciplina
  - Uso de limpeza de dados e engenharia de features; 
  - Teste de diferentes modelos de classificação para comparar suas performances;
  - Avaliação crítica e estruturada utilizando métricas adequadas ao cenário.  
- Lições para projetos futuros
  - Focar em adquirir todos os dados de cada dataset primeiro;
  - Analisar meticulosamente a ordem das operações para evitar data leakage;
  - Pesquisar boas métricas no contexto e utilizá-las desde cedo.
