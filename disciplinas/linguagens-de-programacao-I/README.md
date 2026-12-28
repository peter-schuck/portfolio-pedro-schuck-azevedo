# 🧩 Linguagens de Programação I
**Período:** 2026/2  
**Projeto:** Interpretador para a linguagem L2 <Nome do projeto ou atividade principal>  
**Professor:** Álvaro Freitas Moreira

---

## 🎯 Problema a ser resolvido
Produzir um interpretador para a linguagem com construções imperativas L2, contendo as etapas de análise léxica, sintática e semântica, bem como avaliação big step da semântica operacional, com todas estas etapas seguindo as regras e gramática pré-definidas.

---

## 🏗️ Arquitetura e Tecnologias
Decisões técnicas e a estrutura do sistema:
- Linguagens utilizadas: OCaml
- Gerenciador de projetos: Dune
- Análise sintática: Parser Descendente Recursivo
- Análise léxica: Scanner manual hard-coded
- Interface em linha de comando


---

## 🧱 Boas práticas aplicadas
Práticas de Engenharia de Software seguidas neste projeto:
- Comentários descritivos ao longo do código
- Modularização dos componentes do Interpretador
- Criação de testes automatizados para cada módulo
- Uso do Github para versionamento do projeto
- Emprego de refatoração para tornar o código mais claro

---

## 🤝 Soft Skills e Trabalho em Equipe
Reflexão pessoal sobre como contribuiu no projeto:
> - Liderei o grupo nas divisões de tarefas e andamento do projeto.
> - Trabalhei de forma autônoma na modularização do programa.  
> - Pesquisei sobre distintos métodos de implementação do parser.  
> - Escrevi funções para lidar com diferentes expressões em cada módulo.

---

## 🧪 Exemplos de Código

```ocaml
 | If(e1,e2,e3) ->
      if type_of g e1 <> TBool then raise (TypeError "Condiçao de if-then-else deve ser do tipo bool")
      else 
        let t2 = type_of g e2 in
        let t3 = type_of g e3 in 
        if t2 <> t3 then raise (TypeError "Expressoes do then e do else devem ser do mesmo tipo")
        else t2 
        
  | Id x -> 
      (match lookup x g with
       | Some t -> t
       | None -> raise (TypeError ("Variável não declarada: " ^ x)))
                
  | Let(x,t,e1,e2) -> 
      let t1 = type_of g e1 in
      if t1 <> t then raise (TypeError "Tipo da expressão difere do tipo declarado no Let")
      else type_of (insert x t g) e2
```

---

## 📄 Documentação
Contida em comentários em meio ao código do projeto, disponível em sua totalidade no link para o repositório abaixo. Além disso, é possível conferir as definições da linguagem L2 e suas regras no documento de especificação presente nesta pasta.

- https://github.com/LeonardoDias2002/lp1_trabalho/tree/main/interpretador_lp1

---

## 📈 Resultados e Aprendizados
- O que funcionou bem
    - Organização e comunicação entre os módulos;
    - Execução automatizada de testes para casos comuns e de erro;
    - Interpretação direta de expressões digitadas pelo usuário.
- O que poderia melhorar
    - Leitura de vários programas em um mesmo arquivo;
    - Implementação mais eficiente da memória;
    - Mensagens de erro mais expressivas e intuitivas.
- Conceitos mais aplicados da disciplina
    - Sistemas de tipos e algoritmos para sua inferência;
    - Avaliação da semântica operacional big step;
    - Diferentes estilos de Parsers e suas funcionalidades. 
- Lições para projetos futuros
    - Dividir tarefas opcionais entre todos integrantes;
    - Revisar o projeto inteiro em conjunto com todos membros;
    - Sempre manter um diálogo aberto para tomar decisões.
