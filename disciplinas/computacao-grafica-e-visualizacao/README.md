# 🧩 Computação Gráfica e Visualização <Nome da Disciplina>
**Período:** 2026/1  
**Projeto:** Crashando de Carros <Nome do projeto ou atividade principal>  
**Professor(a):** Eduardo Simões Lopes Gastal

---

## 🎯 Problema a ser resolvido

Desenvolvimento de uma versão simplificada do mapa "Once Upon a Tire" do jogo de corrida "Crash Nitro Kart" de PlayStation 2, feito em C++ com OpenGL.

---

## 🏗️ Arquitetura e Tecnologias
Decisões técnicas e a estrutura do sistema:
- Linguagens de programação utilizadas: C++
- API de renderização gráfica: OpenGL
- Biblioteca para carregar modelos 3D: Tinyobjloader
- Biblioteca de som: Miniaudio
 
---

## 🧱 Boas práticas aplicadas
Práticas de Engenharia de Software seguidas neste projeto:
- Documentação com comentários ao longo do código
- Criação de uma classe para instanciar todos objetos
- Modularização do programa em arquivos com diferentes propósitos
- Uso de refatoração para melhorar a qualidade do código

---

## 🤝 Soft Skills e Trabalho em Equipe
Reflexão pessoal sobre como contribuiu no projeto:
> - Revisei código e corrigi bugs de diferentes arquivos.  
> - Busquei e instanciei certos modelos 3D para o jogo.  
> - Implementei o modelo de iluminação usado na cena virtual.
> - Adicionei diferentes tipos de câmera na aplicação.

---

## 🧪 Exemplos de Código

```c++
glm::vec3 crashPos = crash.getPosition();
        AABB crashBox;
        crashBox.min = crashPos - glm::vec3(0.1f, 0.0f, 0.1f);
        crashBox.max = crashPos + glm::vec3(0.1f, 0.1f, 0.1f);
        
        AABB planoBox;
        planoBox.min = glm::vec3(-10.0f, -2.0f, -10.0f); 
        planoBox.max = glm::vec3(10.0f, -0.5f,  10.0f);

        if ( CheckCollisionAABB(crashBox, planoBox) )
        {
            crash_velocity_y = 0.0f;
            crash.setPosition(crashPos.x, -1.0f, crashPos.z);
        } 
```

---

## 📄 Documentação
Contida em meio ao código dos arquivos do projeto, além de explicações sobre as simplificações empregadas em SPEC.md e um relatório cobrindo outros detalhes no README.md, tudo encontrado no repositório abaixo.

https://github.com/kauanrakoski/trabalho-computacao-grafica

---

## 📈 Resultados e Aprendizados
- O que funcionou bem
  - Coordenação dos membros do projeto nas tarefas;
  - Procura e utilização de modelos 3D e texturas;
  - Controles precisos de jogo e sistema de vitória baseado em checkpoints.
- O que poderia melhorar
  - Adição de elementos mais complexos na iluminação;
  - Melhorar o sistema de colisões com o mapa e NPCs;
  - Incrementar a dinâmica do jogo com uma física mais realista e mais animações.
- Conceitos mais aplicados da disciplina
  - Modelos de iluminação local, especialmente Blinn-Phong;
  - Teste de interseção entre objetos usando AABBs;
  - Emprego de curvas de Bézier para movimentar a câmera inicial.
- Lições para projetos futuros
  - Procurar diferentes modelos 3D antes de escolher os definitivos;
  - Lidar com a colisão e aperfeiçoá-la desde cedo;
  - Manter uma comunicação mais constante entre os integrantes do grupo.