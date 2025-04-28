# Escopo
## Histórias de Usuário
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

## Backlog  
### HU01: Registro de Ingredientes e Recomendação de Receitas  
### HU02: Procura de Receitas por Ingrediente  
### HU03: Procura de Receitas por Categoria  
### HU05: Lista de Compras  

# Estimativa

## Projeto
* Risco 1 - Receitas imprecisas/incompletas/incorretas.
* Risco 2 - Atualizações em sites de receita, implementando medidas anti web scraping, necessitando retrabalho para adquirir novas receitas.
* Risco 3 - Possível demora no desenvolvimento da função de procura.

## Tecnologia
* Risco 4 - Atualizações/deprecações nas ferramentas e/ou bibliotecas podem causar retrabalho.
* Risco 5 - Membros da equipe podem precisar de treino.
* Risco 6 - Possível sobrecarga de servidores/API.

## Pessoa
* Risco 7 - Pode haver alterações no número de membros.
* Risco 8 - Membros podem ficar temporariamente indisponíveis.
* Risco 9 - Pouco interesse.
  
|  `Riscos`  | Impacto | Probabilidade |
|------------|---------|---------------|
| `Risco 1`  | Alto | Baixo |
| `Risco 2`  | Médio | Baixo |
| `Risco 3`  | Médio | Médio |
| `Risco 4`  | Alto | Baixo |
| `Risco 5`  | Alto | Baixo |
| `Risco 6`  | Alto | Baixo |
| `Risco 7`  | Médio | Alto |
| `Risco 8`  | Alto | Médio |
| `Risco 9`  | Alto | Alto |

## Classificação de importância

| Risco | Importância |
| ----- | ----------- |
| Risco 9 | Alta  |
| Risco 7 | Alta  |
| Risco 8 | Alta  |
| Risco 1 | Média |
| Risco 5 | Média |
| Risco 6 | Média |
| Risco 3 | Média |
| Risco 4 | Média |
| Risco 2 | Baixa |

## Ações de Mitigação e contingência

|  `Riscos`  | Probabilidade | Impacto | Contingência |
|------------|---------------|---------| ------------ |
| Risco 1  | Membros do grupo determinarão os sites dos quais receitas serão retiradas | - | Usuários podem reportar receitas imprecisas |
| Risco 2  | - | Paralisar o webscraping em páginas recém atualizadas | Utilização de versões antigas das páginas |
| Risco 3  | Boa documentação | Boa documentação | - |
| Risco 4  | - | Utilizar versões LTS(Long Term Support) dos softwares | Retrabalhar as partes afetadas |
| Risco 5  | Ter profissionais capacitados | - | Treinar os membros |
| Risco 6  | Utilizar algoritmos eficientes nos servidores/API | Implementar servidores escaláveis para o banco de dados/API | - |
| Risco 7  | - | Membros multifuncionais | Remanejar tarefas |
| Risco 8  | - | Membros multifuncionais | - |
| Risco 9  | Marketing | Coletar feedback dos usuários | - |