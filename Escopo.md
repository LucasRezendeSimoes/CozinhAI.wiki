- HU01 - Como interessado em culinária, eu quero encontrar receitas que contém ingredientes que já possuo, para cozinhar.
  - Dado: Usuário está logado e já informou o que possui em casa (Ingredientes e utensílios)
  - Quando: Clicar na aba de pesquisa de receitas (Por categorias ou não)
  - Então:
  - Fluxo normal: O sistema apresenta receitas capazes de serem feitas com os ingredientes e utensílios do usuário

  - Dado: Usuário está logado e já informou o que possui em casa (Ingredientes e utensílios)
  - Quando: Clicar na aba de pesquisa de receitas (Por categorias ou não)
  - Então:
  - Exceção: O usuário não possui ingredientes ou utensílios correspondentes a nenhuma receita, ou nenhuma que lhe interesse. Neste caso, o app sugere receitas aproximadas e indica os itens faltantes para o usuário obter

- HU02 - Como uma pessoa acima do peso, eu quero encontrar por uma receita que possua peito de frango como ingrediente, para encontrar receitas que me auxiliarão a perder peso.
  - Dado: Usuário está logado e já informou o que possui em casa (Ingredientes e utensílios)
  - Quando: Clicar na aba de pesquisa de receitas na categoria Fitness
  - Então:
    - Fluxo normal: O sistema apresenta receitas capazes de serem feitas com os ingredientes e utensílios do usuário que auxiliem na sua meta de reduzir peso de forma saudável
    - Exceção: O usuário não possui ingredientes ou utensílios correspondentes a nenhuma receita, ou nenhuma que lhe interesse. Neste caso, o app sugere receitas aproximadas e indica os itens faltantes para o usuário obter
- HU03 - Como pessoa que precisa de ajuda para montar uma lista de compras, eu quero que uma lista de compras seja montada baseada em quantidades mínimas de ingredientes que eu decidi, para me auxiliar a não esquecer de anotar algo em minha lista.  
- HU04 - Como uma Pessoas com restrições ou preferências alimentares, eu quero visualizar as receitas que se adequam as minhas preferências alimentares, para saber quais ingredientes comprar.  
- HU05 - Como um chefe de cozinha, eu quero encontrar uma receita baseada no tipo de culinária do meu restaurante, para adicionar novos pratos ao cardápio.  