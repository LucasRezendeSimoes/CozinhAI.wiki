# 1 - Operações Candidatas  
|Operação Candidata| Modelo To Be | Casos de Uso |
|-|-|-|
| +Inserir Ingrediente por seleção | Registrar Ingredientes/Gerenciar Lista de Compras | Registrar Ingredientes/Gerenciar Lista de Compras|
| +Inserir Ingrediente por digitação | Registrar Ingredientes/Gerenciar Lista de Compras | Registrar Ingredientes/Gerenciar Lista de Compras |
| +Inserir Ingrediente por código de barra | Registrar Ingredientes | Registrar Ingredientes |
| +Obter resultados de procura | Procurar Receitas | Procurar Receitas |
| +Obter Receitas | Procurar Receitas | Procurar Receitas |
| +Obter dados da receita em site web | Atualizar Informações | - |
| +Atualizar Ingredientes | Atualizar Informações | - |
| +Atualizar Receitas | Atualizar Informações | - |
| +Atualizar Categorias | Atualizar Informações | - |
| +Obter Lista | Gerenciar Lista de Compras/Registrar Ingredientes| Gerenciar Lista de Compras/Registrar Ingredientes |
| +Obter Ingredientes | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras |
| +Obter Categorias | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras | Procurar Receitas/Registrar Ingredientes/Gerenciar Lista de Compras |

# 2 - Serviços Candidatos  
![image](https://github.com/user-attachments/assets/dc5b01ef-3a94-4bd0-9164-b2fb49631874)

# 3 - Camadas de Serviços.
![image](https://github.com/user-attachments/assets/cc1b9713-d888-4cc8-9270-879694bed7bb)

# 4 - Análise de Gaps
|Serviço Candidato | Operação Candidata | Cenário de Reuso |
|-|-|-|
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
