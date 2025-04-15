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
![image](https://github.com/user-attachments/assets/ffec10f3-d0ab-442e-90d6-04ec13ffcee5)
    
<< Serviço Usuário>>  
+Inserir Ingrediente por seleção   
+Inserir Ingrediente por digitação  
+Inserir Ingrediente por código de barra  
+Atualizar Quantidades de Ingredientes  
+Obter Ingredientes e Quantidades cadastradas (Para poder visualizar)  
+Obter lista de receitas  
+Obter dados da receita selecionada  
+Obter lista de compras  
+Obter Ingredientes  
+Obter Categorias  

<<Serviço API>>  
+Obter dados da receita em site web  
 

<<Serviço Web Scraper>>  
+Atualizar Ingredientes  
+Atualizar Receitas  
+Atualizar Categorias  

# 3 - Classifique os serviços candidatos e apresente as camadas de serviços.
## Usuário
### Serviço de tarefa
+Inserir Ingrediente por seleção   
+Inserir Ingrediente por digitação  
+Inserir Ingrediente por código de barra  
+Atualizar Quantidades de Ingredientes  

### Serviço de entidade
+Obter Ingredientes e Quantidades cadastradas (Para poder visualizar)  
+Obter lista de receitas  
+Obter dados da receita selecionada  
+Obter lista de compras  

### Serviço utilitário
+Obter Ingredientes  
+Obter Categorias  

## API
+Obter dados da receita em site web
### Serviço de tarefa
### Serviço de entidade
### Serviço utilitário

## Web Scraper
+Atualizar Ingredientes  
+Atualizar Receitas  
+Atualizar Categorias
### Serviço de tarefa
### Serviço de entidade
### Serviço utilitário

# 4 - Faça uma análise de gaps, levando em consideração os serviços e as operações candidatas.