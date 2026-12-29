# 🧩 IBM SkillsBuild AI Learning Lab
**Período:** 2026/2  
**Projeto:** Sentinela Sicredi <Nome do projeto ou atividade principal>  
**Observação:** Trata-se de um projeto não relacionado com uma disciplina acadêmica, mas sim um desafio da IBM com foco em resolução de problemas da indústria

---

## 🎯 Problema a ser resolvido
Criar um copiloto antifraude com IA integrado a um dashboard que analise transações de cartão de crédito, atribuindo um score de risco, explicando sua decisão e sugerindo uma ação, assim facilitando o trabalho de analistas de fraude bancária e trazendo mais segurança aos clientes.

---

## 🏗️ Arquitetura e Tecnologias
Decisões técnicas e a estrutura do sistema:
- Linguagens utilizadas: Python, JavaScript, CSS e HTML
- Comunicação com a interface: FastAPI
- Fonte dos dados: Um case de transações sintético fornecido pela Sicredi
- Ferramentas do modelo preditivo: LightGBM, Optuna e SHAP
- Interface do usuário: Dashboard com Streamlit e Github Pages


---

## 🧱 Boas práticas aplicadas
Práticas de Aprendizado de Máquina seguidas neste projeto:
- Divisão temporal dos dados em conjunto de treino e teste (80/20)
- Otimização de hiperparâmetros robusta usando Optuna
- Cuidados antes do treinamento para evitar data leakage
- Aplicação de métricas para lidar com desbalanceamento
- Interpretabilidade dos resultados do modelo usando SHAP

---

## 🤝 Soft Skills e Trabalho em Equipe
Reflexão pessoal sobre como contribuiu no projeto:
> - Liderei o grupo no andamento do projeto e produção de código.
> - Trabalhei de forma autônoma na criação e avaliação do modelo.  
> - Pesquisei métricas e bibliotecas mais recomendadas para o contexto.  
> - Criei um número considerável de novas features.

---

## 🧪 Exemplos de Código

```python
def _time_since_last(df: pd.DataFrame, group_col: str, ts_col: str) -> pd.Series:
    """Diferença em segundos entre a transação atual e a anterior do mesmo grupo.
    Primeira transação do grupo recebe NaN."""
    return (
        df.groupby(group_col, sort=False)[ts_col]
        .transform(lambda s: s.diff().dt.total_seconds())
    )

def _high_value_flag(
    df: pd.DataFrame,
    group_col: str,
    amount_col: str,
    multiplier: float = HIGH_VALUE_MULTIPLIER,
) -> pd.Series:
    """Flag binária: 1 se o valor da transação supera `multiplier` × média
    histórica *expandida* do cliente (calculada apenas com transações
    anteriores para evitar data leakage)."""
    def _expanding_flag(s: pd.Series) -> pd.Series:
        # shift(1): média considera apenas transações anteriores
        historical_mean = s.shift(1).expanding().mean()
        return (s > multiplier * historical_mean).astype("int8")

    return df.groupby(group_col, sort=False)[amount_col].transform(_expanding_flag)
```

---

## 📄 Documentação
Contida no repositório de código disponibilizado abaixo, que detalha todos os arquivos do projeto, suas documentações, utilizações e diferentes versões.

- https://github.com/peter-schuck/agente-fraude-bancaria

---

## 📈 Resultados e Aprendizados
- O que funcionou bem
    - Uso de um painel intuitivo para interação do usuário;
    - Treinamento e calibração do modelo preditivo;
    - Criação de features especializadas para fraudes de cartão.
- O que poderia melhorar
    - Mensageria contínua para analisar transações em tempo real;
    - Conexão direta com o associado para confirmar compras suspeitas;
    - Aplicação de mais medidas para o desbalanceamento extremo de classes.
- Conceitos mais aplicados no projeto
    - Considerar o usuário, suas dificuldades e dores atuais;
    - Controle da decisão final mantido em humanos;
    - Interpretabilidade do modelo para compreender seus resultados. 
- Lições para projetos futuros
    - Certificar-se de que todos do grupo estão engajados e motivados;
    - Não sobrecarregar poucos membros com muitas tarefas;
    - Discutir os detalhes do andamento do projeto com frequência.
