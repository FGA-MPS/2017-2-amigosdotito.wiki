# Introdução

<p align="justify">Este presente documento tem como objetivo explanar sobre a aplicação da metodologia DMAIC sobre a StartUp Legal Labs. Mais precisamente na área interna de Requisitos de Software, com base na aplicação do método SCAMPI.</p>

# Definir

### Qual o problema?

<p align="justify">O problema principal da organização relacionado à Engenharia de Requisitos é <b>O Time de Desenvolvimento sobrecarregado com tarefas relacionadas à Gerência de Projeto</b>. Dentro da Startup, como os requisitos são muito voláteis e instáveis, e por não haver uma gerência de requisitos, os desenvolvedores perdem muito tempo com a abstração de informações, onde poderiam estar produzindo em suas área específica.</p>

### Qual o escopo?

<p align="justify">Para responder a questão citada, foi modelado, junto com a empresa, um esboço do processo <b>As-Is</b>, onde foram mapeados alguns problemas presentes.</p>

![as-is](img/diagrama-requirements-as-is.jpg)
Fonte: Autoral

<p align="justify">O processo inicia-se com uma entrevista informal com o cliente e segue com uma elicitação, também informal, feita apenas pelo entrevistador. Durante a fase de elicitação pode haver ou não funcionalidades novas, alterando o escopo do projeto.</p>
<p align="justify">Após esssa elicitação os requisitos são passados para a equipe de desenvolviemnto que as priorizam, de forma informal, e em seguida as implementam. Após isso que é checado com o cliente se existe uma necessidade de alteração e o processo pode voltar para a implementação, caso haja alterações, ou se encerrar.</p>

### Quais as métricas importantes?

As métricas importantes adotadas para esta área foram:

1. Estabilidade dos Requisitos ([ALI, 2006](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.136.8049&rep=rep1&type=pdf))

Sua formula é: N / M

Onde: N = Número total de requisitos no início do projeto e M = Número total de requisitos no final do projeto

Esta métrica foi utilizada para analisar quantitativamente o número de requisitos excedentes no fim do desenvolvimento de um projeto. Seu resultado mostra a discrepância entre o número inicial e o final dos mesmos, mostrando a eficiência da Engenharia de Requisitos do projeto medido. Além disso, podemos aferir através de sua análise, se a equipe de desenvolvimento teve esforço excedente e, consequentemente, se teve mais horas de trabalho alocadas à produção do software.

### Quem são as partes interassadas?

| Interessado  | Descrição  | Expectativa  | Responsabilidades  |
|---|---|---|---|
| Desenvolvedores  | Desenvolvedores da <i>startup Legal Labs.</i>  |  Melhoria na produtividade e na qualidade de desenvolvimento. |  Seguir as melhorias propostas. |
| Cliente  | Parte que valida o _software_ a partir de suas necessidades.  |  Melhoria na qualidade e conformidade do sistema. |  Validar o software a partir de suas necessidades. |

# Mensurar

O objetivo principal nesta fase é coletar dados pertinentes ao escopo do problema. Neste caso, mais especificamente na área de Gerência de Requisitos.

### Quais dados estão disponíveis?

Não há controle ou coleta de métricas por parte da organização, mas a equipe de desenvolvimento se predispôs a coletar os valores e passar para a equipe de melhoria. Como era uma métrica simples de ser coletada, foi um trabalho feito de forma rápida e sem complicações. 


### O dado é preciso?

Não podemos dizer que os dados são 100% precisos, pois foi coletado de forma manual pelos desenvolvedores. Apesar disso, para diminuir a chance de erros, o processo foi feito repetidas vezes para se ter a maior precisão. Assim, os dados coletados foram suficientes para fazer as medições e realizar as análises.

### Que gráficos podemos fazer?

Para as métricas relacionadas à Gerência de Requisitos, foi possível coletar os dados da métrica juntamente com os stakeholders da _StartUp_ em dois softwares desenvolvidos, que são o "Dra. Luzia" e o "Nomos". Com isso, foi gerado dois gráficos referentes à métrica de Estabilidade dos Requisitos.

![Quantidade de Requisitos Peticionador](img/meta-chart.jpeg)
<center>Quantidade de Requisitos do <i>software</i> "Dra. Luzia"</center></br>

![Quantidade de Requisitos Dra Luzia](img/meta-chart-2.jpeg)
<center>Quantidade de Requisitos do <i>software</i> "Nomos"</center></br>

# Analisar

<p align="justify">Nessa fase é onde são verificadas e analisadas as principais causas dos problemas levantados e todos os dados de projetos obtidos até o momento, dando então, suporte para a geração de uma prospota de melhoria.</p>

### Quais são as causas deste problema?

<p align="justify">Para identificar as causas, montou-se um diagrama de causa-efeito com algumas das áreas de maior causa do problema.</p>

![fishbone](./Fishbone_Requisitos.jpg)

<p align="justify">Diagrama de Ishikawa/Fishbone para o problema de Ver. & Val.</p>
<p align="justify">Causa Raiz: <b>Volatilidade do Escopo</b>.</p>

### Onde devemos focar nosso esforço?

<p>Utilizando as causas do Diagrama de <i>Fishbone</i> para identificar onde os esforços deveriam ser focados, foi construido um Diagrama de Pareto para realizar a contagem de quais causas prevalecem no problema. Dessa forma, pode-se ver que a área de "Qualidade" é responsável por mais de 33% de todas as causas. </p>

![Diagrama de Pareto Requisitos](img/pareto-requisitos.png)
<center>Diagrama de Pareto.</center></br>

### Quais pistas foram encontradas?

<p align="justify">Com as causas levantadas para o problema de Gerência de Requisitos, foi visto que as áreas de Qualidade e RH devem ser focadas para melhoria o quanto antes. Após resolver a causa raiz, que é a Volatilidade dos Requisitos, o foco a se atacar deve ser a área de Qualidade, que se sobressai em relação a causas de problemas. Além disso, os problemas apontados nesta são bem graves, onde, a não resolução desses problemas pode trazer complicações para a Legal Labs em projetos futuros.</p>

# Propor Melhorias

<p align="justify">Utilizando o Diagrama de Ishikawa como referência, foram consideradas as principais causas e propostas medidas para tentar minimizar as mesmas. Essas medidas podem ser observadas na tabela abaixo.</p>

|Causa|Ação|
|:--:|:--:|
|Abstração Individual da Informação|Compartilhar entre os integrantes da equipe as informações relevantes para o desenvolvimento, desde a fase inicial de elicitação informal|
|Retrabalho|Criar um processo de Engenharia de Requisitos bem definido, para que as informações sejam devidamente divididas e estruturadas em requisitos bem feitos e que sejam rastreáveis. Além disso, trabalhar em conjunto com a Gerência de Mudanças, para que os impactos e incidentes sejam mínimos e não prejudiquem o andamento do projeto |
|Falta de Rastreabilidade dos Requisitos|Para o correto gerenciamento dos requisitos, deve-se definir uma estratégia de rastreabilidade, atribuindo uma via de mão dupla para as dependências dos requisitos, para obter a visão de produtos gerados e requisitos precursores|
|Volatilidade dos Requisitos||

<!--
Com isso, foi elaborado um modelo **TO-BE** para representar de forma visual as ações de melhorias propostas.
-->

