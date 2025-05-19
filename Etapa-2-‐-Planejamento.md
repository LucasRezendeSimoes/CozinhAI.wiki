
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

# Estimativas de complexidade, esforço, prazo e custo

Estimativas de complexidade  

- **UC01 - Registrar Ingredientes:**  
Tipos de Interação:  Usuário interagindo pela interface gráfica, e uma API acessada interagindo através da rede (TCP/IP)  
Regras de negócio: RN01: O usuário pode registrar os próprios ingredientes  
RN04: O usuário deve escanear um código de barras para registrar um ingrediente pela câmera  
Entidades:  Ingredientes Registrados, Ingredientes  
Tipos de Manipulação:  Ler os ingredientes registrados, Atualizar Ingredientes Registrados, Criar Ingredientes Registrados  

- **UC02 - Procurar Receitas:**  
Tipos de Interação:  Usuário interagindo pela interface gráfica, e uma API acessada interagindo através da rede (TCP/IP)  
Regras de negócio: RN02: Apenas receitas presentes no banco de dados serão recomendadas.  
Entidades:  Ingredientes Selecionados, Categorias Selecionadas, Ingredientes Registrados, Receitas  
Tipos de Manipulação:  Ler Receitas, Atualizar Ingredientes Registrados  

- **UC03 - Gerenciar lista de compras:**  
Tipos de Interação:  Usuário interagindo pela interface gráfica, e uma API acessada interagindo através da rede (TCP/IP)  
Regras de negócio: RN03: O usuário pode criar uma lista de compras com ingredientes que não estão cadastrados.  
Entidades:  Ingredientes Registrados, Lista de Compras, Ingredientes  
Tipos de Manipulação:  Ler Lista de Compras, Atualizar Lista de Compras, Criar Lista de Compras, Atualizar Ingredientes Registrados  

| UC   | Tipos de interação | Regras de negócio | Entidades | Tipos de manipulação | Total PNAs | Coeficiente | PA | DA | PUC |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| UC01: Registrar Ingredientes | 3+2 | 2  | 2  | 3  | 12  | 1 | 12 | 18 | 6 |
| UC02: Procurar Receitas | 3+2 | 1  | 3  | 3  | 12 | 1 | 12 | 18 | 6 |
| UC03: Gerenciar lista de compras | 3+2 | 1  | 2  | 3  | 11 | 1 | 11 | 18 | 5.5 |  

### Estimativas de esforço, prazo e custo

Total: 17.5 PUCS, 350 horas a R$70,00/h com 4 desenvolvedores, 11 (10.937) dias trabalhados, R$24.640,00 em custos    
Total com riscos: 14 dias trabalhados (120% original), arredondado para 15 dias, R$33.600,00 em custos  
Total com riscos e Reuniões: 18 dias trabalhados (15 dias Sprint1, 3 dias Reuniões), R$40.320,00 em custos    

# Identificação riscos de projeto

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

# Cronograma
![Screenshot_2503](https://github.com/user-attachments/assets/50425b9d-5db5-439b-85d1-73b8b518139f)

# Quadro Kanban
![image](https://github.com/user-attachments/assets/043dd2f4-d4d6-43fb-8772-f1497fb74a78)
https://trello.com/b/m0X8sLbb/cozinhai

# Itens de configuração (IC's) e Diretrizes para identificação
## GitHub
* **Características:** Repositório, Wiki, Arquivos.
* **Descrição:** O GitHub é um repositório onde a equipe armazena as informações do projeto e explicamos na wiki o passo a passo de cada parte do projeto.
* **Responsável:** Equipe

## Canvas
* **Características:** Justificativas, Obj SMART, Benefícios, Produto, Requisitos, Stakeholders, Equipe, Premissas, Grupo de Entregas, Restrições, Riscos, Linha do tempo, Custos.
* **Descrição:** O Canvas é uma maneira de organizar e resumir as informações do projeto para os interessados.
* **Responsável:** Equipe

## Kanban
* **Características:** Histórias de usuário, Afazeres, Fazendo, Feito.
* **Descrição:** Maneira de organizar para equipe os afazeres que já estão feitos ou em desenvolvimento.
* **Responsável:** Fernando, Lucas e Murilo

## Cronograma
* **Características:** Dias, Preços, Equipe.
* **Descrição:** Gráfico que mostra o plano de desenvolvimento do projeto.
* **Responsável:** Rodrigo

## AS-IS
* **Características:** Fluxograma.
* **Descrição:** O projeto de maneira simplificada e com problemas ocorrendo.
* **Responsável:** Rodrigo

## TO-BE
* **Características:** Fluxograma.
* **Descrição:** O projeto com os problemas do AS-IS resolvidos e de maneira melhorada.
* **Responsável:** Equipe

## Diagrama de Casos de Uso
* **Características:** Atores, Requisitos funcionais, Aplicativo.
* **Descrição:** Gráfico que mostra o que um usuário pode realizar enquanto interage com o sistema.
* **Responsável:** Murilo e Rodrigo

## Requisitos Não Funcionais
* **Características:** Informações do projeto.
* **Descrição:** Possui informações técnicas do projeto, como linguagens, detalhes e etc.
* **Responsável:** Murilo e Rodrigo

## Regras de Negócio
* **Características:** Exigências do projeto.
* **Descrição:** Maneiras como a equipe decidiu que o projeto seguisse.
* **Responsável:** Murilo e Rodrigo

## Regras para organização dos IC's
Componentes desenvolvidos fora de plataformas online estão organizadas em pastas no repositório. Todas as outras estão com seus históricos salvos nas ferramentas utilizadas (google docs, drawio, etc.)  
Componentes desenvolvidos na Wiki do Github tem suas versões salvas como revisões nas páginas relacionadas às entregas.  
Os componentes práticos do projeto serão organizados em pastas no repositório, divididos em aplicativo, API e aplicação web scraper.

## Regras para o controle de mudanças e de versionamento dos IC's  
Utiliza as ferramentas já presentes no GitHub para fazer o controle de mudanças e versionamento, onde apenas pessoas autorizadas podem editar arquivos, e são salvas mudanças com data e usuário responsável por estas

### Entregas de Gestão
- [Histórico Canvas](https://github.com/LucasRezendeSimoes/CozinhAI/tree/main/Iniciar)
- [Itens de configuração](https://github.com/LucasRezendeSimoes/CozinhAI/wiki/2-%E2%80%90-Plano-de-Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-de-Software-%E2%80%90-GCS) - [Histórico](https://github.com/LucasRezendeSimoes/CozinhAI/wiki/2-%E2%80%90-Plano-de-Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-de-Software-%E2%80%90-GCS/_history)
- [Escopo, riscos, complexidade, estimativas, cronograma, backlog da sprint e quadro kanban](https://github.com/LucasRezendeSimoes/CozinhAI/wiki/3-%E2%80%90-Planejamento) - [Histórico](https://github.com/LucasRezendeSimoes/CozinhAI/wiki/3-%E2%80%90-Planejamento/_history)

### Entregas de Engenharia
- [Histórico diagramas de processos As Is, To Be e casos de uso](https://github.com/LucasRezendeSimoes/CozinhAI/tree/main/Planejamento/Versionamento)
- [Modelos de processos As Is, To Be, casos de uso, regras de negócio e requisitos não funcionais](https://github.com/LucasRezendeSimoes/CozinhAI/wiki/Fase-de-Modelagem) - [Histórico](https://github.com/LucasRezendeSimoes/CozinhAI/wiki/Fase-de-Modelagem/_history)
- [Operações candidatas a serviços, serviços candidatos e análise de gaps](https://github.com/LucasRezendeSimoes/CozinhAI/wiki/Fase-de-An%C3%A1lise) - [Histórico](https://github.com/LucasRezendeSimoes/CozinhAI/wiki/Fase-de-An%C3%A1lise/_history)  
[4 - etapa de sei lá o q](https://github.com/LucasRezendeSimoes/CozinhAI/wiki/Etapa-4-%E2%80%90-Encerramento)