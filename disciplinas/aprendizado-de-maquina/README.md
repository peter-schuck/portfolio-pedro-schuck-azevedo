# 🧩 Aprendizado de Máquina
**Período:** 2026/2  
**Projeto:** Dos Tabuleiros aos Dados Tabulares: O quanto as informações do jogo influenciam sua nota? <Nome do projeto ou atividade principal>  
**Professora:** Mariana Recamonde Mendoza

---

## 🎯 Problema a ser resolvido
Prever a nota média de jogos de tabuleiros a partir de seus distintos atributos, explorando quais aspectos estão associados com notas altas ou baixas, além de apoiar análises exploratórias e estudos sobre jogos de tabuleiros.

---

## 🏗️ Arquitetura e Tecnologias
Decisões técnicas e a estrutura do sistema:
- Linguagens utilizadas: Python
- Principais bibliotecas empregadas: Pandas, NumPy, Scikit Learn e Shap
- Fonte dos dados: BoardGameGeek
- Modelos de Regressão otimizados: Random Forest, XGBoost, LightGBM e CatBoost
- Métricas de avaliação usadas: MAE, RMSE, R2 e MedAE


---

## 🧱 Boas práticas aplicadas
Práticas de Aprendizado de Máquina seguidas neste projeto:
- Divisão dos dados em conjunto de treino e teste (80/20)
- Validação Cruzada Aninhada Repetida no treino (3 folds internos, 5 externos, 2 repetições)
- Remoção de variáveis altamente correlacionadas com o alvo
- Aplicação de métricas para lidar com vários outliers
- Interpretabilidade dos resultados do modelo usando SHAP

---

## 🤝 Soft Skills e Trabalho em Equipe
Reflexão pessoal sobre como contribuiu no projeto:
> - Liderei o grupo nas divisões de tarefas e andamento do projeto.
> - Trabalhei de forma autônoma na avaliação dos resultados.  
> - Pesquisei métricas e algoritmos mais recomendados para o contexto.  
> - Criei um número considerável de novas features.

---

## 🧪 Exemplos de Código

```python
cv_inner = KFold(n_splits=3, shuffle=True, random_state=SEED)
cv_outer = RepeatedKFold(n_splits=5, n_repeats=2, random_state=SEED)

modelos_base = {
    "Random Forest": RandomForestRegressor(random_state=SEED, criterion='squared_error'),
    "XGBoost": xgb.XGBRegressor(random_state=SEED, objective='reg:absoluteerror'),
    # subsample_freq=1 é necessário: sem ele o LightGBM ignora o subsample
    "LightGBM": lgb.LGBMRegressor(random_state=SEED, objective='regression_l1',
                                  subsample_freq=1, verbose=-1)#,
    # # allow_writing_files=False evita criar a pasta catboost_info a cada treino
    "CatBoost": CatBoostRegressor(random_seed=SEED, loss_function='MAE', 
                                   verbose=0, allow_writing_files=False),  
}
```

---

## 📄 Documentação
Contida no relatório sobre o spot-checking realizado e model card do modelo final gerado, além da apresentação de slides que expõe de maneira mais objetiva os resultados, e os links dos Google Colabs que contém o código do spot-checking (1) e do modelo final (2).

- (1): https://colab.research.google.com/drive/1ot_Pe682VBvgcZMDdEc3RkmimhGDnrcv
- (2): https://colab.research.google.com/drive/1d5MxuhtyU90HE5J5Z7_wCGvQpklJED6G

---

## 📈 Resultados e Aprendizados
- O que funcionou bem
    - Construção do pipeline de pré-processamento;
    - Uso de visualizações claras para demonstrar resultados;
    - Treinamento dos modelos robusto e modularizado.
- O que poderia melhorar
    - Análise mais aprofundada dos erros de predição;
    - Criação de novas features com os atributos originais;
    -  Investigação do desempenho interseccional entre atributos.
- Conceitos mais aplicados da disciplina
    - Realização de um Spot-Checking com diferentes algoritmos;
    - Utilização do conjunto de teste apenas na avaliação do modelo final;
    - Interpretação do modelo usando conceitos de explicabilidade em ML. 
- Lições para projetos futuros
    - Definir o escopo e contexto do projeto desde cedo;
    - Sempre delimitar as tarefas entre os integrantes do grupo;
    - Revisar frequentemente as partes de todos os membros.
