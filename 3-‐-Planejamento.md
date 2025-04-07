# Plano de Gestão de Configuração de Software (GCS)
![image](https://github.com/user-attachments/assets/3083d524-d99d-4394-9cf5-c8e0d6c989e1)
# Estimativas de complexidade  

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

- **UC03 - Criar lista de compras:**  
Tipos de Interação:  Usuário interagindo pela interface gráfica, e uma API acessada interagindo através da rede (TCP/IP)  
Regras de negócio: RN03: O usuário pode criar uma lista de compras com ingredientes que não estão cadastrados.  
Entidades:  Ingredientes Registrados, Lista de Compras, Ingredientes  
Tipos de Manipulação:  Ler Lista de Compras, Atualizar Lista de Compras, Criar Lista de Compras, Atualizar Ingredientes Registrados  

| UC   | Tipos de interação | Regras de negócio | Entidades | Tipos de manipulação | Total PNAs | Coeficiente | PA | DA | PUC |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| UC01: Registrar Ingredientes | 3+2 | 2  | 2  | 3  | 12  | 1 | 12 | 18 | 6 |
| UC02: Procurar Receitas | 3+2 | 1  | 3  | 3  | 12 | 1 | 12 | 18 | 6 |
| UC03: Criar lista de compras | 3+2 | 1  | 2  | 3  | 11 | 1 | 11 | 18 | 5.5 |  

Total: 17.5 PUCS, 350 horas a R$70,00/h, 11 (10.937) dias trabalhados, R$6.160,00 em custos    
Total com riscos: 14 dias trabalhados (120% original), arredondado para 15 dias, R$8.400,00 em custos  
Total com riscos e Reuniões: 17 dias trabalhados (15 dias Sprint1, 2 dias Reuniões), R$9.520,00 em custos    

# Quadro Gantt
![image](https://github.com/user-attachments/assets/881674d7-d418-4a35-8d37-55291f6d9981)

# Quadro Kanban
![image](https://github.com/user-attachments/assets/043dd2f4-d4d6-43fb-8772-f1497fb74a78)
https://trello.com/b/m0X8sLbb/cozinhai


# Estimativa de riscos
### Projeto
* Risco 1 - Receitas imprecisas/incompletas/incorretas.
* Risco 2 - Atualizações em sites de receita, implementando medidas anti web scraping, necessitando retrabalho para adquirir novas receitas.
* Risco 3 - Possível demora no desenvolvimento da função de procura.

### Tecnologia
* Risco 4 - Atualizações/deprecações nas ferramentas e/ou bibliotecas podem causar retrabalho.
* Risco 5 - Membros da equipe podem precisar de treino.
* Risco 6 - Possível sobrecarga de servidores/API.

### Pessoa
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

### Classificação de importância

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

### Ações de Mitigação e contingência

|  `Riscos`  | Probabilidade | Impacto | Contingência |
|------------|---------------|---------| ------------ |
| Risco 1  | Membros do grupo determinarão os sites dos quais receitas serão retiradas | Aceita | Usuários podem reportar receitas imprecisas |
| Risco 2  | Aceita | Paralisar o webscraping em páginas recém atualizadas | Utilização de versões antigas das páginas |
| Risco 3  | Boa documentação | Boa documentação | Aceita |
| Risco 4  | Aceita | Utilizar versões LTS(Long Term Support) dos softwares | Retrabalhar as partes afetadas |
| Risco 5  | Ter profissionais capacitados | Aceita | Treinar os membros |
| Risco 6  | Utilizar algoritmos eficientes nos servidores/API | Implementar servidores escaláveis para o banco de dados/API | Aceita |
| Risco 7  | Aceita | Membros multifuncionais | Remanejar tarefas |
| Risco 8  | Aceita | Membros multifuncionais | Aceita |
| Risco 9  | Marketing | Coletar feedback dos usuários | Aceita |