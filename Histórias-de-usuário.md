### HU01
- HU01 - Como interessado em culinária, eu quero encontrar receitas que contém ingredientes que já possuo, para cozinhar.
  - Fluxo normal:
    - Dado: Usuário informou ingredientes suficientes para algumas receitas.
    - Quando: Clicar na aba de pesquisa de receitas.
    - Então: O sistema apresenta receitas capazes de serem feitas com os ingredientes registrados.
  - Exceção:
    - Dado: Usuário informou ingredientes insuficientes para qualquer receita.
    - Quando: Clicar na aba de pesquisa de receitas .
    - Então: O sistema apresenta sugestões de receitas que utilizam o mínimo de ingredientes que o usuário não registrou.

### HU02
- HU02 - Como uma pessoa acima do peso, eu quero encontrar por uma receita que possua peito de frango como ingrediente, para encontrar receitas que me auxiliarão a perder peso.
  - Fluxo normal:
    - Dado: Usuário informou ingredientes suficientes para receitas que se adequam aos parâmetros de procura. 
    - Quando: Clicar na aba de pesquisa de receitas e selecionar peito de frango como ingrediente.
    - Então: O sistema apresenta receitas capazes de serem feitas com os ingredientes especificados e registrados pelo usuário.
  - Exceção:
    - Dado: Usuário informou ingredientes insuficientes para receitas que se adequam aos parâmetros de procura. 
    - Quando: Clicar na aba de pesquisa de receitas e selecionar peito de frango como ingrediente.
    - Então: O sistema sugere receitas com os ingredientes especificados, mesmo se o usuário não possui ingredientes suficientes, priorizando as receitas com a menor quantidade de ingredientes faltantes.

### HU03
- HU03 - Como uma Pessoas com restrições ou preferências alimentares, eu quero visualizar as receitas que se adequam as minhas preferências alimentares, para saber quais ingredientes comprar.  
  - Fluxo normal:
    - Dado: Usuário informou ingredientes suficientes para receitas que se adequam aos parâmetros de procura.
    - Quando: Clicar na aba de pesquisa de receitas e selecionar Vegetariano como categoria.
    - Então: O sistema apresenta receitas que possuem a categoria especificada na procura.
  - Exceção:
    - Dado: Usuário informou ingredientes insuficientes para receitas que se adequam aos parâmetros de procura. 
    - Quando: Clicar na aba de pesquisa de receitas e selecionar Vegetariano como categoria.
    - Então: O sistema sugere receitas com as categorias especificadas, mesmo se o usuário não possui ingredientes suficientes, priorizando as receitas com a menor quantidade de ingredientes faltantes.

### HU04
- HU04 - Como um chefe de cozinha, eu quero encontrar uma receita baseada no tipo de culinária do meu restaurante, para adicionar novos pratos ao cardápio.
   - Fluxo normal:
    - Dado: Usuário informou ingredientes suficientes para receitas que se adequam aos parâmetros de procura.
    - Quando: Clicar na aba de pesquisa de receitas e selecionar Mexicana como categoria.
    - Então: O sistema apresenta receitas que possuem a categoria especificada na procura.
  - Exceção:
    - Dado: Usuário informou ingredientes insuficientes para receitas que se adequam aos parâmetros de procura. 
    - Quando: Clicar na aba de pesquisa de receitas e selecionar Mexicana como categoria.
    - Então: O sistema sugere receitas com as categorias especificadas, mesmo se o usuário não possui ingredientes suficientes, priorizando as receitas com a menor quantidade de ingredientes faltantes.

### HU05
- HU05 - Como pessoa que precisa de ajuda para montar uma lista de compras, eu quero que uma lista de compras seja montada baseada em quantidades mínimas de ingredientes que eu decidi, para me auxiliar a não esquecer de anotar algo em minha lista.  
  - Fluxo normal:
    - Dado: Usuário já informou a quantidade mínima de ingredientes, tendo alguns ingredientes abaixo deste mínimo.
    - Quando: Usuário clica na aba de lista de compras.
    - Então: O aplicativo mostrará a lista de compras baseado na diferença entre os ingredientes atuais e o mínimo registrado.
  - Exceção:
    - Dado: Usuário já informou a quantidade mínima de ingredientes, mas nenhum ingrediente está abaixo deste mínimo.
    - Quando: Usuário clica na aba de lista de compras.
    - Então: O aplicativo mostrará uma mensagem alertando o usuário que a lista está vazia.