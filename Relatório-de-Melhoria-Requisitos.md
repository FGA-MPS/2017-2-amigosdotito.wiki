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

### O dado é preciso?
Não há controle ou coleta de métricas por parte da organização, mas a equipe de desenvolvimento se predispôs a coletar os valores e passar para a equipe de melhoria. Assim, os dados coletados foram suficientes para fazer as medições e realizar as análises.

### Que gráficos podemos fazer?

Para a Gerência de Requisitos, foi possível coletar os dados da métrica juntamente com os stakeholders da _StartUp_ para apenas um determinado software, que é o "Peticionador". Com isso, foi criado um gráfico referentes à métrica relacionada aos requisitos do projeto.

![Tempo de integração](img/meta-chart.jpeg)
<center>Quantidade de Requisitos do <i>software</i> "Peticionador"</center></br>

# Analisar

<p align="justify">Nessa fase é onde são verificadas e analisadas as principais causas dos problemas levantados e todos os dados de projetos obtidos até o momento, dando então, suporte para a geração de uma prospota de melhoria.</p>

### Quais são as causas deste problema?

<p align="justify">Para identificar as causas, montou-se um diagrama de causa-efeito com algumas das áreas de maior causa do problema.</p>

![fishbone](./Fishbone_Requisitos.jpg)

<p align="justify">Diagrama de Ishikawa/Fishbone para o problema de Ver. & Val.</p>
<p align="justify">Causa Raiz: <b>Time de Desenvolvimento sobrecarregado com tarefas relacioandas a Gerência de Requisitos</b>.</p>

### Onde devemos focar nosso esforço?
### Quais pistas foram encontradas?

# Propor Melhorias

### Do we have the right solutions?
### How will we verify the solutions work?
### Have the solutions been piloted?
### Have we reduced variation?
