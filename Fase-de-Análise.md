1. Liste as operações candidatas a serviços (analise o modelo tobe e os fluxos dos casos de uso)
2. Especifique os serviços candidatos (agrupe as operações candidatas por entidade e/ou contexto lógico)
3. Classifique os serviços candidatos e apresente as camadas de serviços.
4. Faça uma análise de gaps, levando em consideração os serviços e as operações candidatas.

# 1 - Liste as operações candidatas a serviços (analise o modelo tobe e os fluxos dos casos de uso)  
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

# 2 - Especifique os serviços candidatos (agrupe as operações candidatas por entidade e/ou contexto lógico)  
![image](https://github.com/user-attachments/assets/5aa2a40e-2ed7-4ee5-a491-bc946a998e3b)

# 3 - Classifique os serviços candidatos e apresente as camadas de serviços.
![image](https://github.com/user-attachments/assets/11daccf1-1048-4d27-9a8f-6cfae7c3cf3f)

# 4 - Faça uma análise de gaps, levando em consideração os serviços e as operações candidatas.
|Serviço Candidato | Operação Candidata | Cenário de Reuso |
|-|-|-|
| Serviço Web Scraper | Obter dados da receita em site web | Operação não existente|
| Serviço API | Obter dados da receita em site web | Operação não existente|
| Serviço API | Atualizar Ingredientes | Operação não existente |
| Serviço API | Atualizar Receitas | Operação não existente |
| Serviço Usuário | Atualizar Categorias | Operação não existente |
| Serviço Usuário | Inserir Ingredientes por seleção | Operação não existente |
| Serviço Usuário | Inserir Ingredientes por digitação | Operação não existente |
| Serviço Usuário | Atualizar Quantidades de ingredientes | Operação não existente |
| Serviço Usuário | Obter Ingredientes e quantidades cadastradas (Para poder visualizar) | Operação não existente |
| Serviço Usuário | Obter lista de receitas | Operação não existente |
| Serviço Usuário | Obter dados da receita selecionada | Operação não existente |
| Serviço Usuário | Obter Lista de compras | Operação não existente |
| Serviço Usuário | Obter Ingredientes | Operação não existente |
| Serviço Usuário | Obter Categorias | Operação não existente |