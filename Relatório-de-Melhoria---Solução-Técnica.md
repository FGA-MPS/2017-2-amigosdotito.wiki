

# Definir
"O objetivo principal nesta fase é simplesmente anotar o que atualmente conhecemos sobre o problema, definir objetivos e definir a afirmação do problema" ([CHANDEL, ROHIT and KUMAR, SANTOSH, 2016](http://www.erpublications.com/uploaded_files/download/download_27_02_2016_15_58_11.pdf))

- Qual é o problema?
Como é possível observar no [Termo de Abertura](https://github.com/FGA-MPS/2017-2-amigosdotito/wiki/Termo-de-Abertura), o problema geral referente à solução técnica é a **falta de aderência constante do processo de solução técnica**.

- Qual é o Escopo?

Para representar o escopo da atividade de solução técnica, foi modelado um mapeamento de processos As-Is.
![As-Is](https://i.imgur.com/EgTDGdk.png)


- Quais as métricas importantes?
As métricas importantes que serão adotadas para análise deste problema serão número de commits e número de linhas de código. 

# Mensurar
O objetivo principal nesta fase é coletar dados pertinentes ao escopo do problema ([CHANDEL, ROHIT and KUMAR, SANTOSH, 2016](http://www.erpublications.com/uploaded_files/download/download_27_02_2016_15_58_11.pdf)).

- Quais dados estão disponíveis?
Para analisar o problema, foram coletados dados dos números de commits e linhas de código durante 13 semanas do processo de solução técnica da _StartUp_.

|Semana|Commits|linhas de código|
|:--:|:--:|:--:|
|1|10|102|
|2|12|104|
|3|35|611|
|4|12|94|
|5|11|118|
|6|13|83|
|7|12|131|
|8|8|98|
|9|8|90|
|10|30|704|
|11|8|101|
|12|41|1102|
|13|8|108|

 Uma análise mais visual pode ser realizada pelo gráfico abaixo.
![commits](https://i.imgur.com/WnpKzYN.png)

Com essas informações, foi possível concluir que o processo de solução técnica existente na _StartUp_ não é seguido a risca, pois a variação de algumas das atividades do processo se mostra totalmente discrepante do ponto de vista sequencial.

# Analisar
- Quais são as causas deste problema?

Para identificar as causas, montou-se um diagrama de causa-efeito com algumas das áreas de maior causa do problema.
![fishbone](https://i.imgur.com/9F0r45Q.png)

- Onde devemos focar nosso esforço?
Para responder tal pergunta, foi criado um diagrama de pareto.

![pareto](https://i.imgur.com/kyh0h6L.png)

- Quais pistas foram encontradas?
Com o diagrama de pareto foi possível observar que a regra do 80/20 se aplica às questões de Tempo do processo.

# Propor Melhorias
Tendo em vista as causas mais influentes do problema, foram propostas medidas para tentar minimizar tais causas. A tabela abaixo explicita tais ações.

|Causa|Ação|
|:--:|:--:|
|Falta de um Cronograma|Criação e manutenção de um cronograma por parte do desenvolvedor sênior da equipe.|
|Sobrecarga de Demanda|Demandas que não constem no cronograma deverão ser aguardadas ou deverão ser contabilizadas como hora extra|
|Mudança repentina de Entrega|Mudanças repentinas de Entrega que burlem o cronograma deverão ser aceitas por todo o time de desenvolvimento.|

Para representar melhor as ações propostas, foi elaborado um modelo TO-BE.
![to-be](https://i.imgur.com/2UerTw5.png)