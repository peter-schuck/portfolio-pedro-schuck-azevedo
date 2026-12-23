# 🧩 Engenharia de Software
**Período:** 2026/2  
**Projeto:** Plataforma de Extensão Universitária  <Nome do projeto ou atividade principal>  
**Professor(a):** Letícia dos Santos Machado

---

## 🎯 Problema a ser resolvido
Desenvolver um protótipo de alta fidelidade para uma plataforma de extensão universitária que permita pesquisa e filtro, cadastro e inscrição em atividades de extensão.

---

## 🏗️ Arquitetura e Tecnologias
Decisões técnicas e a estrutura do sistema:
- Linguagens utilizadas: HTML, CSS e JavaScript
- Modelo de Ciclo de Vida: Incremental
- Arquitetura: Single Page Application em camadas
- Testes: Classes de equivalência e valores limite
- Método de correção das funcionalidades: Spec Driven Development

---

## 🧱 Boas práticas aplicadas
Práticas de Engenharia de Software seguidas neste projeto:
- Comentários descritivos ao longo do código
- Uso de testes automatizados para verificação
- Documentação com distintos diagramas UML
- Benchmarking com soluções atuais de outras universidades

---

## 🤝 Soft Skills e Trabalho em Equipe
Reflexão pessoal sobre como contribuiu no projeto:
> - Liderei o grupo na divisão e acompanhamento de tarefas.  
> - Unifiquei os múltiplos casos de teste.  
> - Revisei a coesão entre os artefatos produzidos.  
> - Elaborei diagramas e redigi boa parte do relatório.

---

## 🧪 Exemplos de Código

```css
/* Result of checking a code for the current coordinator (activityId = the one being edited, if any) */
function checkRegistro(code, activityId) {
  const r = REGISTRO[code];
  if (!code) return { ok: false, msg: 'Informe o código.' };
  if (!r) return { ok: false, msg: `O código ${code} não existe no sistema de extensão da UFRGS.` };
  if (r.situacao !== 'aprovado') return { ok: false, r, msg: `A atividade ${code} está com situação "${r.situacao}". Só atividades aprovadas podem ser publicadas.` };
  if (r.coordId !== me()) return { ok: false, r, msg: `O código ${code} pertence a outro coordenador (${r.coordenador}).` };
  const used = ACTIVITIES.find(a => a.cod === code && a.id !== activityId && a.status === 'published');
  if (used) return { ok: false, r, msg: `O código ${code} já está em uso pela atividade publicada "${used.title}".` };
  return { ok: true, r };
}
```

---

## 📄 Documentação
Contida principalmente no relatório produzido ao longo do desenvolvimento do protótipo, que inclui artefatos gerados durante a análise de requisitos, definições de testes e arquitetura, experimentações e conclusões sobre o projeto. Além disso, é possível acessar os links com o código em si (1) e o próprio protótipo executando (2).

- (1): https://github.com/arthurvrr/extensao-ufrgs-inf01127
- (2): https://arthurvrr.github.io/extensao-ufrgs-inf01127/

---

## 📈 Resultados e Aprendizados
- O que funcionou bem
    -  Estética geral do protótipo;
    -  Divisão das tarefas entre os membros;
    -  Redação colaborativa do relatório.
- O que poderia melhorar
    - Revisão mais meticulosa por todos participantes;
    - Integração com uma base de dados real;
    - Simplificar acúmulo de informações nas telas.
- Conceitos mais aplicados da disciplina
    - Construção de Diagramas UML;
    - Especificações e análise dos requisitos;
    - Definições arquiteturais e de teste.
- Lições para projetos futuros
    - Manter uma comunicação mais ativa entre os integrantes;
    - Esclarecer detalhes ambíguos do projeto desde cedo;
    - Unir as distintas partes produzidas com mais frequência.
