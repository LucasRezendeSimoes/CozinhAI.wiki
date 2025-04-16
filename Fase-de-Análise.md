1. Liste as operações candidatas a serviços (analise o modelo tobe e os fluxos dos casos de uso)
2. Especifique os serviços candidatos (agrupe as operações candidatas por entidade e/ou contexto lógico)
3. Classifique os serviços candidatos e apresente as camadas de serviços.
4. Faça uma análise de gaps, levando em consideração os serviços e as operações candidatas.

# 1 - Liste as operações candidatas a serviços (analise o modelo tobe e os fluxos dos casos de uso)  
|Operação Candidata|
|-|
+Inserir Ingrediente por seleção
+Inserir Ingrediente por digitação  
+Inserir Ingrediente por código de barra  
+Atualizar Quantidades de Ingredientes  
+Obter Ingredientes e Quantidades cadastradas  
+Obter lista de receitas  
+Obter dados da receita selecionada  
+Obter dados da receita em site web  
+Atualizar Ingredientes  
+Atualizar Receitas  
+Atualizar Categorias  
+Obter lista de compras  
+Obter Ingredientes  
+Obter Categorias   

# 2 - Especifique os serviços candidatos (agrupe as operações candidatas por entidade e/ou contexto lógico)  
![image](https://github.com/user-attachments/assets/5aa2a40e-2ed7-4ee5-a491-bc946a998e3b)

# 3 - Classifique os serviços candidatos e apresente as camadas de serviços.

# 4 - Faça uma análise de gaps, levando em consideração os serviços e as operações candidatas.
|Serviço Candidato | Operação Candidata | Cenário de Reuso |
|-|-|-|
| Serviço Web Scraper | Web Scraper | Obter dados da receita em site web | Operação não existente|
| Serviço API | Web Scraper | Obter dados da receita em site web | Operação não existente|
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