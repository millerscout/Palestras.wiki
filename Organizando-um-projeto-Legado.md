# Organizando um projeto legado

### Motivação
Durante minha carreira, estive em projetos onde o projeto estava monolítico e não havia automatização ou metodologias que facilitassem minha vida como developer, cada deploy era problemático e sempre rolava aquela tensão.

particularmente quando estou com um projeto ser utilizar testes, CI,CD e métodos para detecção de falhas e/ou automatização de tarefas me sinto desconfortável, ainda mais quando a falha é detectada apenas pelo usuário final :( .

### Principais Benefícios
1) Sanidade mental (afinal, você possui teste automatizado)
2) os testes são efetuados via database-inmemory utilizando Effort.Ef6 (eu gosto de inmemory-database ¯\\__\_(´.´)__\_/¯., acho mais simples.
3) Abstração de certos pontos da aplicação facilitando outros tipos de testes e maior controle de estabilidade, uma vez que você poderá efetuar Mock na parte de teste unitário.
4) possibilidade de migrar as regras de negócio diretamente para o repositório,  quais benefícios? No projeto que está neste git apresento uma forma interessante de adicionar uma regra de negócio, onde o repositório retorna uma exception de validação com a lista de erros que precisam ser corrigidos.

### Requisitos
  - mindset da equipe 
  - utilizar Entity Framework 4+
  - Dot Net Framework 4.6.2

### Primeiros Passos (ordenado por prioridade)

1) Mindset: antes de "meter a mão no código", você precisará conversar com o time que atua no projeto e apresentar os benefícios de padronizar o acesso a banco e abstrair algumas camadas da aplicação pra conseguir ter mais controle do que ocorre no sistema, sem o mindset e o objetivo a equipe não vai sentir-se motivada.

2) O exemplo na pasta: `\Palestra\ComoOrganizarUmProjetoLegado` está com EF6, onde efetuei alterações no T4  para acrescentar ao construtor uma propriedade como contexto do Effort,