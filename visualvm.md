**Overview da Ferramenta:**
O VisualVM é uma ferramenta que permite o monitoramento e análise em tempo real da execução da Java Virtual Machine.
Dentre as muitas possibilidades apresentadas pela ferramenta, estão as de mostrar as especificações da máquina que está servindo de host para a JVM, gráficos em tempo real para o monitoramento de uso de memória, processos sendo executados, threads, além do profiling que pode ser utilizado para observar o desempenho da aplicação com relação às especificações da máquina.
Além das funções pré definidas, ainda se pode instalar plugins para realizar uma análise ainda mais completa da aplicação java.
***


**Atividade Supervisionada**
Para a execução da atividade supervisionada, utilizei o jogo Minecraft, já que o mesmo utiliza a JVM como base e os resultados coletados são demonstrados nas seguintes capturas:
![Overview](https://github.com/dhiineres/ls2017/blob/master/img/VisualVM/Overview.PNG)  
![Gráficos ](https://github.com/dhiineres/ls2017/blob/master/img/VisualVM/Monitor.PNG)  
![Mais Threads](https://github.com/dhiineres/ls2017/blob/master/img/VisualVM/Threads2.PNG)
![Garbage Collector](https://github.com/dhiineres/ls2017/blob/master/img/VisualVM/GarbageCollector.PNG)  

Porém, não foi possível realizar as funções de Sampling e Profiling com a aplicação, pois a mesma sofria de crashes por volta de 70% de conclusão do profiling, portanto realizei a análise do próprio visualVM, como mostrado na seguinte captura:
![Sampler](https://github.com/dhiineres/ls2017/blob/master/img/VisualVM/Sampler.PNG)  