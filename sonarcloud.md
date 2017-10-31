**Respostas das Questões levantadas a respeito do sonarcloud**

1. O código analisado possui quantas linhas de código?  
  - 66 mil (65,724) linhas de código em java.  

2. Quantos “bugs” conhecidos?
  - 137 bugs já resolvidos, 7 finalizados sem resolução, 3 falsos positivos e 71 remoções.  

3. Há “code smells”?  
  - Existem 184 code smells no código em questão.  

4. Quantos testes fazem parte do projeto?  
  - Há um total de 2,322 testes unitários no projeto.  

5. Há muito código duplicado? Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade.  
  - Há um total de 1,433 linhas de código duplicadas, destas sendo 61 blocos de código e 45 arquivos.
  Um exemplo de código duplicado se encontra nas classes BadAbstractClassNameCheck.java e BadClassNameCheck.java, ambas filhas da classe BaseTreeVisitor.java que implementam a interface JavaFileScanner.
  Um modo para resolver exclusivamente a _duplicidade do código_ seria tornar a classe BadAbstractClassNameCheck.java filha de BadClassNameCheck.java, criando um override apenas para o método visitClass e definindo o método boolean isAbstract.

6. Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?  
  - A classe com maior percentual de cobertura é a BaseTreeVisitor.java, com 99.5% de cobertura.  