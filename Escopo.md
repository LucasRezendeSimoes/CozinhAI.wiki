### HU01
- HU01 - Como interessado em culinária, eu quero encontrar receitas que contém ingredientes que já possuo, para cozinhar.
  - Fluxo normal:
    - Dado: Usuário está logado e informou ingredientes suficientes para algumas receitas.
    - Quando: Clicar na aba de pesquisa de receitas.
    - Então: O sistema apresenta receitas capazes de serem feitas com os ingredientes informados.
  - Exceção:
    - Dado: Usuário está logado e informou ingredientes insuficientes para qualquer receita.
    - Quando: Clicar na aba de pesquisa de receitas .
    - Então: O sistema apresenta sugestões de receitas que utilizam o mínimo de ingredientes que o usuário não possui.

### HU02
- HU02 - Como uma pessoa acima do peso, eu quero encontrar por uma receita que possua peito de frango como ingrediente, para encontrar receitas que me auxiliarão a perder peso.
  - Fluxo normal:
    - Dado: Usuário está logado e já informou o que possui em casa (Ingredientes e utensílios).
    - Quando: Clicar na aba de pesquisa de receitas na categoria Fitness.
    - Então: O sistema apresenta receitas capazes de serem feitas com os ingredientes e utensílios do usuário que auxiliem na sua meta de reduzir peso de forma saudável.
  - Exceção:
    - Dado: Usuário está logado e já informou o que possui em casa (Ingredientes e utensílios).
    - Quando: Clicar na aba de pesquisa de receitas na categoria Fitness.
    - Então: O usuário não possui ingredientes ou utensílios correspondentes a nenhuma receita, ou nenhuma que lhe interesse. Neste caso, o app sugere receitas aproximadas e indica os itens faltantes para o usuário obter.

- Dado: Usuário está logado e informou ingredientes suficientes para algumas receitas.
  - Quando: Clicar na aba de pesquisa de receitas.
  - Fluxo normal: O sistema apresenta receitas capazes de serem feitas com os ingredientes informados.

  - Dado: Usuário está logado e informou ingredientes insuficientes para qualquer receita.
  - Quando: Clicar na aba de pesquisa de receitas .
  - Exceção: O sistema apresenta sugestões de receitas que utilizam o mínimo de ingredientes que o usuário não possui.

### HU03
- HU03 - Como pessoa que precisa de ajuda para montar uma lista de compras, eu quero que uma lista de compras seja montada baseada em quantidades mínimas de ingredientes que eu decidi, para me auxiliar a não esquecer de anotar algo em minha lista.  
  - Fluxo normal:
    - Dado que a pessoa esteja logada e já informou a quantidade mínima de ingredientes.
    - Quando a pessoa clicar no botão referente à lista de compras.
    - Então o aplicativo mostrará a lista de compras já com os ingredientes faltantes adicionados.
  - Exceção:
    - Dado que a pessoa não tenha informado a quantidade mínima de ingredientes.
    - Quando a pessoa clicar no botão referente à lista de compras.
    - Então o aplicativo mostrará a lista de compras junto a uma mensagem alertando o usuário que o mesmo não adicionou nenhum ingrediente.

### HU04
- HU04 - Como uma Pessoas com restrições ou preferências alimentares, eu quero visualizar as receitas que se adequam as minhas preferências alimentares, para saber quais ingredientes comprar.  
  - Fluxo normal:
    - Dado que a pessoa esteja logada e já informou as restrições e preferências.
    - Quando a pessoa inserir os ingredientes que possui e pesquisar por receitas.
    - Então o aplicativo mostrará as receitas que possuem tais ingredientes e que se adequem às preferências e restrições.
  - Exceção:
    - Dado que a pessoa esteja logada, informou as restrições e preferências, mas não exista nenhuma receita que se adeque às preferências ou ingredientes disponíveis.
    - Quando a pessoa pesquisar por receitas.
    - Então o aplicativo mostrará receitas semelhantes que possuam ingredientes além dos citados.

### HU05
- HU05 - Como um chefe de cozinha, eu quero encontrar uma receita baseada no tipo de culinária do meu restaurante, para adicionar novos pratos ao cardápio.
  - Fluxo normal:
    - Dado: Usuário está logado e informou ingredientes suficientes para algumas receitas.
    - Quando: Clicar na aba de pesquisa de receitas no tópico desejado (Ex: comida mexicana).
    - Então: O sistema apresenta receitas do tópico capazes de serem feitas com os ingredientes informados.
  - Exceção:
    - Dado: Usuário está logado e informou ingredientes insuficientes para qualquer receita.
    - Quando: Clicar na aba de pesquisa de receitas no tópico desejado (Ex: comida mexicana).
    - Então: O sistema apresenta sugestões de receitas do tópico que utilizam o mínimo de ingredientes que o usuário não possui.