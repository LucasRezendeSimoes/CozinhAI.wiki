1. Liste as operações candidatas a serviços (analise o modelo tobe e os fluxos dos casos de uso)
2. Especifique os serviços candidatos (agrupe as operações candidatas por entidade e/ou contexto lógico)
3. Classifique os serviços candidatos e apresente as camadas de serviços.
4. Faça uma análise de gaps, levando em consideração os serviços e as operações candidatas.

# 1 - Operações Candidatas  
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

# 2 - Serviços Candidatos  
![image](https://github.com/user-attachments/assets/42406496-5508-483c-a76a-59fa9d6131d8)

# 3 - Camadas de Serviços.
![image](https://github.com/user-attachments/assets/791723a7-99f2-4e30-90a6-55f6b9e3c4d9)

# 4 - Análise de Gaps
|Serviço Candidato | Operação Candidata | Cenário de Reuso |
|-|-|-|
| Serviço Usuário | Obter lista de receitas | Operação não existente |
| Serviço Usuário | Obter dados da receita selecionada | Operação não existente |
| Serviço Usuário | Obter Gerenciar Lista de Compras | Operação não existente |
| Serviço Usuário | Obter Ingredientes Registrados | Operação não existente |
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