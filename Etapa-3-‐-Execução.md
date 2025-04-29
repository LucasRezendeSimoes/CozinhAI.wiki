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
| Fluxo Principal | 1. O usuário seleciona a opção de lista de compras no menu principal. <br> 2. O aplicativo retorna um menu drop-down com os diferentes ingredientes e o botão “Visualizar Lista”. <br>3. O usuário adiciona ingredientes e as quantidades mínimas desejadas na lista de compras. <br>4. O usuário seleciona “Salvar” para salvar a lista de compras. <br>5. O aplicativo retorna a lista de compras e um botão “Comprei!”. <br>6. O usuário seleciona o botão “Comprei!”. <br>7. O aplicativo incrementa os ingredientes presentes na lista no seu registro de ingredientes. |
| Fluxo Alternativo | 1. O usuário seleciona a aba de lista de compras no menu principal. <br> 2. O aplicativo retorna um menu drop-down com os diferentes ingredientes e o botão “Visualizar Lista”. <br>3. O usuário seleciona o botão “Visualizar Lista”. <br>4. O aplicativo retorna a lista de compras e um botão “Comprei!”. <br>5. O usuário seleciona o botão “Comprei!“. <br>6. O aplicativo incrementa os ingredientes presentes na lista no seu registro de ingredientes e manda uma mensagem de confirmação. |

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
| +Inserir Ingrediente por seleção | Registrar Ingredientes | Registrar Ingredientes|
| +Inserir Ingrediente por digitação | Registrar Ingredientes | Registrar Ingredientes |
| +Inserir Ingrediente por código de barra | Registrar Ingredientes | Registrar Ingredientes |
| +Atualizar Quantidades de Ingredientes | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras |
| +Obter Ingredientes e Quantidades cadastradas | Procurar Receitas | Procurar Receitas |
| +Obter lista de receitas | Procurar Receitas | Procurar Receitas |
| +Obter dados da receita selecionada | Procurar Receitas | Procurar Receitas |
| +Obter dados da receita em site web | Atualizar Informações | - |
| +Atualizar Ingredientes | Atualizar Informações | - |
| +Atualizar Receitas | Atualizar Informações | - |
| +Atualizar Categorias | Atualizar Informações | - |
| +Obter lista de compras | Gerenciar Lista de Compras | Gerenciar Lista de Compras |
| +Obter Ingredientes | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras |
| +Obter Categorias | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras |

## Serviços Candidatos  
![image](https://github.com/user-attachments/assets/cf7339a4-25ee-4fe5-af15-806784900e88)

## Camadas de Serviços.
![image](https://github.com/user-attachments/assets/791723a7-99f2-4e30-90a6-55f6b9e3c4d9)

## Análise de Gaps
|Serviço Candidato | Operação Candidata | Cenário de Reuso |
|-|-|-|
| Serviço Usuário | Inserir Usuário | Operação não existente |
| Serviço Usuário | Atualizar Usuário | Operação não existente |
| Serviço Usuário | Deletar Usuário | Operação não existente |
| Serviço Usuário | Obter Usuário | Operação não existente |
| Serviço Busca por Receitas| Obter lista de receitas | Operação não existente |
| Serviço Busca por Receitas| Obter dados da receita selecionada | Operação não existente |
| Serviço Busca por Receitas| Atualizar Quantidades de Ingredientes | Operação não existente |
| Serviço Busca por Receitas| Obter Ingredientes | Operação não existente |
| Serviço Busca por Receitas| Obter Categorias | Operação não existente |
| Serviço Extrair Receitas de sites Web | Obter dados da receita em site web | Operação não existente |
| Serviço Comunicação com API | Atualizar Ingredientes | Operação não existente |
| Serviço Comunicação com API | Atualizar Receitas | Operação não existente |
| Serviço Comunicação com API | Atualizar Categorias | Operação não existente|
| Serviço Gerenciar Lista de Compras | Inserir Ingrediente por seleção | Operação não existente |
| Serviço Gerenciar Lista de Compras | Inserir Ingrediente por digitação | Operação não existente |
| Serviço Gerenciar Lista de Compras | Atualizar Quantidades de Ingredientes | Operação não existente |
| Serviço Gerenciar Lista de Compras | Obter Ingredientes | Operação não existente |
| Serviço Gerenciar Lista de Compras | Obter Categorias | Operação não existente |
| Serviço Gerenciar Ingredientes em casa | Inserir Ingrediente por seleção | Operação não existente |
| Serviço Gerenciar Ingredientes em casa | Inserir Ingrediente por digitação | Operação não existente |
| Serviço Gerenciar Ingredientes em casa | Inserir Ingrediente por código de barra | Operação não existente |
| Serviço Gerenciar Ingredientes em casa | Atualizar Quantidades de Ingredientes | Operação não existente |
| Serviço Gerenciar Ingredientes em casa | Obter Ingredientes Registrados | Operação não existente |
| Serviço Gerenciar Ingredientes em casa | Obter Ingredientes | Operação não existente |
| Serviço Gerenciar Ingredientes em casa | Obter Categorias | Operação não existente |

# Fase de design

As Is/To Be: https://drive.google.com/file/d/1sl1kdJhoJCRY-mcKWz_bmJ9-z_4tOWPw/view?usp=sharing  

Serviço Usuário  
Serviço Busca por Receitas  
Serviço Extrair Receitas de sites Web  
Serviço Comunicação com API  
Serviço Gerenciar Lista de Compras  
Serviço Gerenciar Ingredientes em casa  

## Especificar os esquemas de mensagens dos serviços
  ### A adicionar: Imagem dos esquemas de mensagens de todos os serviços  
## Especificar as interfaces dos serviços.
  ### A adicionar: Imagem das interfaces de todos os serviços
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