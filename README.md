# 🎯 Desafio de Projeto: Coleta e Processamento de dados com Power BI

Este repositório integra um Desafio de Projeto da DIO, onde o objetivo é aplicar as etapas de coleta, obtenção e transformação de dados com Power BI e MySQL na Azure.

## 🛠️ Ferramentas Utilizadas
- **Power BI Desktop**: A ferramenta principal para modelagem, visualização de dados e criação de relatórios..
- **MySQL**: Sistema de gerenciamento de banco de dados relacional de código aberto.
- **Azure**: Plataforma de computação em nuvem.

## Descrição do Desafio:
- Criação de instância MySQL no Azure
-	Criação do banco de dados com base disponível no GitHub
-	Integração com Power BI
-	Transformações e modelagem dos dados

Após fazer toda a criação da instância do MySQL no Azure com os dados, foi feita a integração com o Power BI, onde foi realizada a transformação e modelagem dos dados.

## Etapas de transformação e modelagem dos dados

A transformação dos dados no Power BI incluiu: 

1. Verificação dos cabeçalhos e tipos de dados.
2. Modificação dos valores monetários para o tipo double preciso.
3. Verificação da existência dos nulos e analise a remoção. 

Em employee apresentou um colaborador nulo em Super_ssn, sem gerente. Para evitar que esse registro apareça como vazio, atribui o próprio colaborador como gerente temporariamente.

4. Verificação se há algum departamento sem gerente.
5. Verificação do número de horas dos projetos.
6. Separar colunas complexas.

Separação da coluna `address` em `Number`, `Street`, `City` e `State`. 

7. Mescle as colunas de Nome e Sobrenome para ter apenas uma coluna definindo os nomes dos colaboradores
Foi mesclado as colunas `Fname`,`Minit`,`Lname` = `Name`.

![print1](https://github.com/SanyMirelly/dio_project_coleta_processamento_dados/blob/main/Assets/Print%201.png)
Na imagem acima, apresentam-se as transformações citadas.


8. Mesclar consultas employee e departament para criar uma tabela employee com o nome dos departamentos associados aos colaboradores. A mescla terá como base a tabela employee.

![print2](https://github.com/SanyMirelly/dio_project_coleta_processamento_dados/blob/main/Assets/Print%202.png)

**Defina o que é Mesclar consulta e Combinar consulta? Explique por que não podemos utilizar o Combinar nesta operação?**
**Mesclar**: Esta operação une colunas de duas tabelas diferentes com base em uma ou mais colunas comuns (chaves de relacionamento).
**Combinar**: Esta operação empilha linhas de duas ou mais tabelas uma em cima da outra, criando uma única tabela mais longa. 
Não podemos utilizar nessa operação, porque queremos enriquecer uma tabela com colunas de outra, fazendo assim a mesclagem dos dados. 

9. Realize a junção dos colaboradores e respectivos nomes dos gerentes. 

Foi realizado pela consulta SQL , a query utilizada no processo foi:

```SQL 
SELECT concat(e.Fname," ",e.Lname) as Nome_Colaborador, e.Ssn as Colaborador_SSN, concat(g.Fname, " ",g.Lname) as Nome_Gerente, g.Ssn as Gerente_SSN
 FROM  employee e
inner join employee g on e.Super_ssn = g.Ssn;
```

![print3](https://github.com/SanyMirelly/dio_project_coleta_processamento_dados/blob/main/Assets/Print%203.png)

10. Mescle os nomes de departamentos e localização. Isso fará que cada combinação departamento-local seja único. Isso irá auxiliar na criação do modelo estrela em um módulo futuro.

![print4](https://github.com/SanyMirelly/dio_project_coleta_processamento_dados/blob/main/Assets/Print%204.png)

**Explique por que, neste caso supracitado, podemos apenas utilizar o mesclar e não o atribuir?**
O Power Query é uma linguagem de transformação de dados funcional e, por isso, não suporta a atribuição direta a colunas já criadas (como em linguagens imperativas como Python ou VBA), ela gera novos estados dos dados a cada etapa de transformação.

14. Agrupe os dados a fim de saber quantos colaboradores existem por gerente.

![print5](https://github.com/SanyMirelly/dio_project_coleta_processamento_dados/blob/main/Assets/Print%205.png)

## Relatório Corporativo Final
![relatorio](https://github.com/SanyMirelly/dio_project_coleta_processamento_dados/blob/main/Assets/Relatorio.png).

## Conclusão
Este projeto resultou na integração de dados em nuvem e na construção de um modelo analítico eficiente no Power BI, após transformações relevantes.
