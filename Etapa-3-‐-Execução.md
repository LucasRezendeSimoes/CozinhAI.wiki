# Fase de modelagem
As Is/To Be: https://drive.google.com/file/d/1sl1kdJhoJCRY-mcKWz_bmJ9-z_4tOWPw/view?usp=sharing  
Documento Final: https://docs.google.com/document/d/1zDgglVIc_shtjJzbQMDybtOpuhHzq3px/edit   
Slides:  https://docs.google.com/presentation/d/1FPaUhagDgFBj-t-0AWk1-3pKFKLep_h4e6P5QZkRRxs/edit?usp=sharing

## Modelo de Processo AS IS
![asis Procurar R](https://github.com/user-attachments/assets/70469bae-8578-4454-9f35-1ca52067a7ea)  
![asis Registrar I](https://github.com/user-attachments/assets/eb9c2987-cf23-484d-b579-d24b61edff2b)  
![Diagrama sem nome](https://github.com/user-attachments/assets/d64c4d64-5382-4f4f-b60d-eb21080fb61c)

## Modelo de Processo To Be
![tobe procura](https://github.com/user-attachments/assets/cfb03dce-bc7d-4331-89d6-8042c9288947)
![tobe registra](https://github.com/user-attachments/assets/85281087-08a4-45e1-aed2-d7579defb5f1)
![Diagrama sem nome](https://github.com/user-attachments/assets/d880a5a9-9738-4a8d-9ef5-0053d9ceba06)
![Screenshot_2504](https://github.com/user-attachments/assets/0a4052ee-bcb5-4a7c-8ddc-fffe7e9e33f5)

## Diagrama de Casos de uso
![casos](https://github.com/user-attachments/assets/c78cf8c0-ab49-4282-b391-5d9dc8824e8a)

## Especificação dos Casos de uso

### Procurar Receitas
| Nome | Procurar Receitas |
| ------------- | ------------- |
| Descrição | O usuário pode procurar por receitas, especificando os ingredientes e/ou categorias desejados. |
| Ator | Usuário |
| Pré-Condição | Estar com o aplicativo aberto |
| Pós-Condição | - |
| Fluxo Principal | 1. O usuário acessa a opção de procurar receitas.<br> 2. O aplicativo retorna um menu drop-down com as categorias.<br>3. O usuário seleciona e confirma as categorias desejadas.<br>4. O aplicativo retorna um menu drop-down com os ingredientes.<br>5. O usuário seleciona e confirma os ingredientes desejados.<br>6. O aplicativo com base nas categorias e ingredientes selecionados retorna a(s) receita(s).<br>7. O usuário seleciona uma receita.<br>8. O aplicativo retorna os dados da receita.<br>9. O usuário seleciona o botão de “Cozinhei!”, marcando que cozinhou a receita.<br>10. O aplicativo reduz os ingredientes registrados pela quantidade especificada na receita. |
| Fluxo Alternativo | - |

### Registrar Ingredientes

| Nome | Registrar Ingredientes |
| ------------- | ------------- |
| Descrição | O usuário pode cadastrar os ingredientes presentes em casa por meio de seleção, de digitação ou por meio de uma foto. |
| Ator | Usuário |
| Pré-Condição | Estar com o aplicativo aberto |
| Pós-Condição | O aplicativo possui os ingredientes cadastrados. |
| Fluxo Principal | 1. O usuário seleciona a opção de registrar os ingredientes no menu principal. <br> 2. O aplicativo retorna um menu drop-down com os diferentes ingredientes presentes no banco de dados, um botão para a função câmera e um botão para inserir um ingrediente que não está presente no menu. <br>3. O usuário seleciona e confirma os ingredientes desejados. <br>4. O aplicativo retorna uma lista com os ingredientes e solicitando as quantidades desejadas. <br>5. O usuário seleciona as quantidades desejada e confirma. <br>6. O aplicativo retorna os ingredientes com as quantidades. <br>7. O usuário confirma. <br>8. O aplicativo retorna uma mensagem de confirmação. |
| Fluxo Alternativo (Código de barras) |  1. O usuário seleciona a opção de registrar os ingredientes no menu principal. <br> 2. O aplicativo retorna um menu drop-down com os diferentes ingredientes e um botão para a função câmera e um botão para inserir um ingrediente que não está presente no menu. <br>3. O usuário seleciona a opção câmera e escaneia o código de barras do produto. <br>4. O aplicativo retorna qual item foi escaneado. <br>5. O usuário insere a quantidade daquele ingrediente e confirma. <br>6. O aplicativo retorna uma mensagem de confirmação. |
| Fluxo Alternativo (Digitar o ingrediente) |1. O usuário seleciona a opção de registrar os ingredientes no menu principal. <br> 2. O aplicativo retorna um menu drop-down com os diferentes ingredientes presentes no banco de dados, um botão para a função câmera e um botão para inserir um ingrediente que não está presente no menu. <br>3. O usuário seleciona a opção de digitar/criar o ingrediente e digita o nome do ingrediente <br>4. O sistema cria o ingrediente com o nome digitado. <br>5. O usuário insere a quantidade daquele ingrediente e confirma. <br>6. O aplicativo retorna uma mensagem de confirmação. |

### Gerenciar Lista de Compras

| Nome | Gerenciar Lista de Compras |
| ------------- | ------------- |
| Descrição | O usuário pode utilizar o aplicativo para gerenciar sua lista de compras. |
| Ator | Usuário |
| Pré-Condição | Estar com o aplicativo aberto |
| Pós-Condição | - |
| Fluxo Principal | 1. O Aplicativo apresenta ao usuário uma lista com os ingredientes cadastrados (se houverem) e um menu com os botões "Adicionar à Lista", "Remover da Lista" e "Sair" <br>2. O usuário seleciona a opção "Adicionar à Lista". <br>3. O aplicativo requisita os ingredientes do banco de dados e apresenta-os em um menu drop-down ao usuário, junto a um botão escrito "Adicionar Ingrediente Específico".<br>4. O cliente seleciona um dos ingredientes do menu drop-down.<br>5. O cliente digita a quantidade do ingrediente que será adicionado à lista de compras e confirma.<br>6. O aplicativo atualiza a lista de compras, adicionando o ingrediente e sua quantidade à lista de compras.<br>7. Retornar para o passo 1.|
| Fluxo alternativo (Adicionar ingrediente específico) | 1. O Aplicativo apresenta ao usuário uma lista com os ingredientes cadastrados (se houverem) e um menu com os botões "Adicionar à Lista", "Remover da Lista" e "Sair"<br>2. O usuário seleciona a opção "Adicionar à Lista".<br>3. O aplicativo requisita os ingredientes do banco de dados e apresenta-os em um menu drop-down ao usuário, junto a um botão escrito "Adicionar Ingrediente Específico".<br>4. O cliente seleciona a opção "Adicionar Ingrediente Específico".<br>5. O cliente digita o nome do ingrediente a ser adicionado à lista de compras.<br>6. O cliente digita a quantidade do ingrediente que será adicionado à lista de compras e confirma.<br>7. O aplicativo atualiza a lista de compras, adicionando o ingrediente e sua quantidade à lista de compras.<br>8. Retornar para o passo 1.|
| Fluxo alternativo (Remover ingrediente) | 1. O Aplicativo apresenta ao usuário uma lista com os ingredientes cadastrados (se houverem) e um menu com os botões "Adicionar à Lista", "Remover da Lista" e "Sair"<br>2. O usuário seleciona a opção "Remover da Lista".<br>3. O usuário seleciona os ingredientes presentes na lista de compras que deseja remover.<br>4. O usuário digita a quantidade dos ingredientes que serão removidos da lista e confirma.<br>5. O aplicativo atualiza a lista de compras, removendo o ingrediente e sua quantidade da lista de compras e os adicionando aos ingredientes registrados.<br>6. Retornar para o passo 1.|
|Fluxo alternativo (Sair da lista)|1. O Aplicativo apresenta ao usuário uma lista com os ingredientes cadastrados (se houverem) e um menu com os botões "Adicionar à Lista", "Remover da Lista" e "Sair"<br>2. O usuário seleciona a opção "Sair".<br>3. O processo se encerra. |

### Detalhamento de Tarefas
| Nome | Apresentar Lista |
|---|---|
| Dados de entrada | Requisição |
| Detalhamento | O aplicativo recebe a requisição do cliente para visualizar a lista.<br>O aplicativo retorna a lista de compras para o usuário.|
| Dados de saída | Lista de compras |

| Nome | Apresentar Ingredientes Padrão |
|---|---|
| Dados de entrada | requisição, ingredientes presentes no banco de dados |
| Detalhamento | O aplicativo recebe a requisição do cliente para visualizar a lista.<br>O aplicativo requisita os ingredientes padrão para a API.<br>O aplicativo recebe os ingredientes da API e os retorna ao usuário em um menu.|
| Dados de saída | Ingredientes Pardão |

| Nome | Atualizar Lista de Compras |
|---|---|
| Dados de entrada | Ingredientes, Quantidade |
| Detalhamento |O aplicativo recebe o ingrediente e a quantidade do usuário.<br>O aplicativo atualiza a lista de compras, adicionando ou removendo o ingrediente escolhido pelo usuário.<br>O aplicativo retorna uma confirmação para o cliente:<br>- Lista atualizada com sucesso.|
| Dados de saída | Confirmação |

| Nome | Solicitar categorias |
|---|---|
| Dados de entrada | Solicitação, lista de categorias |
| Detalhamento | O usuário acessa o aplicativo e seleciona a função de Procurar receitas<br>O usuário seleciona a opção de categorias possíveis (Exemplo: Mexicana, Vegana, etc)<br>O sistema solicita as categorias possíveis<br>O sistema retorna ao usuário a lista de categorias possíveis para serem selecionadas |
| Dados de saída | Categorias |


| Nome | Solicitar ingredientes |
|---|---|
| Dados de entrada | Solicitação, lista de ingredientes |
Detalhamento | Após a seleção de categorias, o aplicativo apresenta a opção de seleção de ingredientes<br>O usuário seleciona a opção de ingredientes possíveis (Exemplo: Frango, ovo, etc)<br>O sistema solicita as ingredientes possíveis<br>O sistema retorna ao usuário a lista de ingredientes possíveis para serem selecionadas |
| Dados de saída | Ingredientes |


| Nome | Solicitar receitas |
|---|---|
| Dados de entrada | Ingredientes já registrados pelo usuário |
| Detalhamento | O aplicativo envia para a API os parâmetros de busca da receita, categoria, ingredientes e lista de ingredientes registrados pelo usuário<br>A API retorna receitas correspondentes com os parâmetros recebidos, priorizando receitas que contenham ingredientes registrados pelo usuário |
| Dados de saída | Lista de receitas |


| Nome | Selecionar receita |
|---|---|
| Dados de entrada | Solicitação, dados da receita |
| Detalhamento | O usuário seleciona uma das receitas retornadas pelo aplicativo<br>O aplicativo solicita à API os dados da receita selecionada<br>A API retorna instruções e ingredientes utilizados<br>Aplicativo exibe dados para o usuário |
| Dados de saída | Dados da receita |

| Nome | Cozinhar |
|---|---|
| Dados de entrada | Confirmação |
| Detalhamento | Após selecionar uma receita, o usuário pode confirmar que a utilizou<br>O aplicativo recebe a confirmação e a lista de ingredientes utilizadas na receita<br>O aplicativo decrementa a quantidade utilizada na receita de cada ingrediente da lista de ingredientes do usuário |
| Dados de saída |  |

| Nome |  |
|---|---|
| Dados de entrada |  |
| Detalhamento |  |
| Dados de saída |  |

| Nome |  |
|---|---|
| Dados de entrada |  |
| Detalhamento |  |
| Dados de saída |  |

| Nome |  |
|---|---|
| Dados de entrada |  |
| Detalhamento |  |
| Dados de saída |  |

| Nome |  |
|---|---|
| Dados de entrada |  |
| Detalhamento |  |
| Dados de saída |  |

| Nome |  |
|---|---|
| Dados de entrada |  |
| Detalhamento |  |
| Dados de saída |  |

### Atualizar Informações
| Nome | Atualizar Informações |
| ------------- | ------------- |
| Descrição | A API atualiza as informações do banco de dados a partir dos dados coletados pelo Web-Scraper |
| Ator | API |
| Pré-condição | Web-Scraper possuir informações novas, API estar funcionando |
| Pós-condição | Dados no banco de dados atualizados |
| Fluxo Principal | 1. O Web-Scraper envia os dados da receita para a API.<br>2. A API atualiza os dados dos ingredientes.<br>3. A API atualiza os dados das categorias.<br>4. A API atualiza os dados das receitas. |
| Fluxo Alternativo | - |

## Especificação das Regras de Negócio
| RN | Descrição |
| - | - |
| RN01| O usuário pode registrar os próprios ingredientes (Os ingredientes não necessariamente precisam estar cadastrados no banco de dados). |
| RN02| O usuário pode criar uma lista de compras com ingredientes que não estão cadastrados. |
| RN03 | Apenas as receitas presentes no banco de dados serão recomendadas. |
| RN04 | O usuário deve escanear um código de barras para registrar um ingrediente pela câmera. |

## Especificação de Requisitos não funcionais
| RNF | Descrição |
| - | - |
| RNF01| Banco de dados PostgreSQL com as receitas. |
| RNF02| Programa de web scraping criado utilizando Python, para adquirir receitas de sites de culinária, as armazenar no banco de dados e retornar solicitações do aplicativo. |
| RNF03 | Front-end do Aplicativo responsivo. |
| RNF04 | Aplicativo recomenda receitas baseadas nos ingredientes cadastrados. |
| RNF05| O aplicativo será desenvolvido utilizando ReactNative. |
| RNF06| O aplicativo possuirá uma conexão segura com a API. |
| RNF07 | A API estará disponível 24/7. |
| RNF08 | A API responderá em até 5 segundos. |
| RNF09 | O aplicativo estará disponível em sistemas operacionais Android e IOS. |

# Fase de analise

## Operações Candidatas  
|Operação Candidata| Modelo To Be | Casos de Uso |
|-|-|-|
| +Inserir Ingrediente por seleção | Registrar Ingredientes/Gerenciar Lista de Compras | Registrar Ingredientes/Gerenciar Lista de Compras|
| +Inserir Ingrediente por digitação | Registrar Ingredientes/Gerenciar Lista de Compras | Registrar Ingredientes/Gerenciar Lista de Compras |
| +Inserir Ingrediente por código de barra | Registrar Ingredientes | Registrar Ingredientes |
| +Atualizar Lista | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras |
| +Inserir parametros de procura | Procurar Receitas | Procurar Receitas |
| +Obter resultados de procura | Procurar Receitas | Procurar Receitas |
| +Obter Receitas | Procurar Receitas | Procurar Receitas |
| +Obter dados da receita em site web | Atualizar Informações | - |
| +Atualizar Ingredientes | Atualizar Informações | - |
| +Atualizar Receitas | Atualizar Informações | - |
| +Atualizar Categorias | Atualizar Informações | - |
| +Obter Lista | Gerenciar Lista de Compras/Registrar Ingredientes| Gerenciar Lista de Compras/Registrar Ingredientes |
| +Obter Ingredientes | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras |
| +Obter Categorias | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras |

## Serviços Candidatos  
![image](https://github.com/user-attachments/assets/00efa746-e6c5-4f22-9320-16d77be9e427)

## Camadas de Serviços. 
![image](https://github.com/user-attachments/assets/6f619320-0f42-4397-9926-92c0eb1dcf11)

## Análise de Gaps
|Serviço Candidato | Operação Candidata | Cenário de Reuso |
|-|-|-|
| Serviço Busca por Receitas| Inserir parametros de procura | Operação não existente |
| Serviço Busca por Receitas| Obter resultados de procura | Operação não existente |
| Serviço Extrair Receitas de sites Web | Obter dados da receita em site web | Operação não existente |
| Serviço API | Atualizar Ingredientes | Operação não existente |
| Serviço API | Atualizar Receitas | Operação não existente |
| Serviço API | Atualizar Categorias | Operação não existente|
| Serviço API | Obter Ingredientes | Operação não existente|
| Serviço API | Obter Receitas | Operação não existente|
| Serviço API | Obter Categorias | Operação não existente|
| Serviço Gerenciar Listas | Inserir Ingrediente por seleção | Operação não existente |
| Serviço Gerenciar Listas | Inserir Ingrediente por digitação | Operação não existente |
| Serviço Gerenciar Listas | Inserir Ingrediente por código de barra | Operação não existente |
| Serviço Gerenciar Listas | Atualizar Lista | Operação não existente |
| Serviço Gerenciar Listas | Obter Lista | Operação não existente |

# Fase de design

As Is/To Be: https://drive.google.com/file/d/1sl1kdJhoJCRY-mcKWz_bmJ9-z_4tOWPw/view?usp=sharing  

Serviço Usuário  
Serviço Busca por Receitas  
Serviço Extrair Receitas de sites Web  
Serviço Comunicação com API  
Serviço Gerenciar Lista de Compras  
Serviço Gerenciar Ingredientes em casa  

## Especificar os esquemas de mensagens dos serviços
  ![image](https://github.com/user-attachments/assets/40f70ecb-4829-487f-be8c-d37f1c5e2394)
## Especificar as interfaces dos serviços.
  ![image](https://github.com/user-attachments/assets/c67f5a4c-dd03-45cc-bb97-ff4a81c1a149)
## Especificar as Políticas e SLAs de cada serviço.   
  ### Usuário   
  - Usuário precisa de conexão à internet para utilizar o aplicativo  

  ### Busca por Receitas
  - Serviço recomenda receitas baseadas nos ingredientes cadastrados.  
  - Serviço mostra apenas receitas presentes no banco de dados.  

  ### Extrair Receitas de sites Web  
  - A extração das receitas acontece em intervalos programados  

  ### Gerenciar Lista de Compras
  - O usuário pode criar uma lista de compras com ingredientes que não estão cadastrados.

  ### Comunicação com API  
  - API deve ter tempo de resposta de no máximo 5 segundos.  
  - API deve estar disponível 24/7.  

  ### Gerenciar Ingredientes em casa  
  - O usuário pode registrar os próprios ingredientes.  
  - O usuário deve escanear um código de barras para registrar um ingrediente pela câmera.  

## Elaborar os diagramas de realização de cada serviço.
<!-- ![image](https://github.com/user-attachments/assets/4e0d1219-c642-41f2-99f6-d99fb2b2a6bc)-->

### Buscar por receitas
![BPC](https://github.com/user-attachments/assets/6f0bebc0-66fd-4547-bee9-b8f7e5afa2b6)
<!-- ![image](https://github.com/user-attachments/assets/744c1244-2131-4998-a224-53c57ad34b08)  -->

### Obter dados de receitas em sites web
![RSW](https://github.com/user-attachments/assets/24c7a674-d010-4868-a74c-9e77fcbba0e9)
<!--![image](https://github.com/user-attachments/assets/8ee4d098-548b-4ae0-a836-b2f3fa1bd363)-->

### Gerenciar Lista de compras
![GL](https://github.com/user-attachments/assets/cb4a1210-c0c8-44fc-9695-ea78b68a9c8f)
<!-- ![image](https://github.com/user-attachments/assets/d9271690-84e8-44e7-87dc-7dfc1a2c72a9)-->