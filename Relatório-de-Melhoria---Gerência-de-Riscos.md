# Introdução
<p align="justify">&emsp;&emsp;Este presente documento tem como objetivo explanar sobre a aplicação da metodologia DMAIC sobre a <i>StartUp</i> Legal Labs, mais precisamente na área interna de Gerência de Riscos.</p>

# Definir
<p align="justify">&emsp;&emsp;Essa etapa tem o objetivo principal de definir e tomar nota dos passos que são tomados atualmente pela organização em questão, de forma a conhecer e entender melhor o que pode estar errado no processo da empresa que possam estar ocasionando riscos e como esses riscos devem ser geridos.</p>

### Qual o problema?
<p align="justify">&emsp;&emsp;Como foi apresentado no <a href="https://github.com/FGA-MPS/2017-2-amigosdotito/wiki/Termo-de-Abertura">Termo de Abertura</a>, os problemas gerais da organização, na área de riscos do projeto, são:</p>

* falta de dinheiro para monetizar o valor do projeto na fase inicial da Startup;

* falha nos processos de desenvolvimento de software; 

* projetos feitos às pressas com desenvolvimento rápido e sem metodologia; 

* produto desenvolvido pode não sustentar os custos dos projetos; 

* gerência de equipe não é suficiente; 

* queda nos níveis de qualidade do produto devido à não utilização de metodolodias apropriadas para o desenvolvimento de softwares;

* necessidade do contexto é muito ampla.

### Qual o escopo?
<p align="justify">&emsp;&emsp;A empresa não possui nenhuma Gerência de Riscos implantada e por isso não possui escopo definido.</p>

### Quais as métricas importantes?
<p align="justify">&emsp;&emsp;As métricas importantes adotadas para esta área foram duas:</p>

> 1. O tempo para a entrega do projeto a partir do escopo do mesmo a ser entregue;

> 2. Número de alterações nos requisitos no tempo da entrega do produto;

### Quem são as partes interassadas?
| Interessado  | Descrição  | Expectativa  | Responsabilidades  |
|---|---|---|---|
| Desenvolvedores  | Desenvolvedores da <i>startup Legal Labs.</i>  |  Gerência da equipe e riscos. |  Seguir as melhorias propostas. |


# Mensurar
<p align="justify">&emsp;&emsp;Nessa fase tem como objetivo coletar dados e fatos sobre o escopo do problema.</p>

### Quais dados estão disponíveis?
<p align="justify">&emsp;&emsp;Como na organização não é feita quaisquer coleta de métricas, não foi possível utilizar dados históricos precisos para ser feita a análise, dessa forma os dados confiáveis utilizados foram coletados pela equipe de melhoria junto a organização, para esta etapa.</p>

<p align="justify">&emsp;&emsp;Para a coleta dos dados sobre o tempo de integração foram analisados os registros de abertura de merge requests, atos de intergração e contabilizada a sua diferença. A planilha de coleta pode ser verificada <a href="https://docs.google.com/spreadsheets/d/1iw8ngP17SlFqgO3IVwbVu1SH_fjlz0l6Azl9DRetRRw/edit">aqui</a>.</p>

<p align="justify">&emsp;&emsp;Um outro dado a ser utilizado foi o tempo para a implementação de um Mínimo Produto Viável até a entrega e/ou apresentação para os possíveis clientes. Esse dado foi coletado de maneira subjetiva, por meio de uma breve entrevista com um de seus desenvolvedores.</p>

### O dado é preciso?
<p align="justify">&emsp;&emsp;Os dados correspondentes aos <i>merge requests</i> realizados pela equipe são confiáveis e podem se dizer precisos. O dado referente ao tempo, exato, desde a criação do projeto até o dia de sua entrega não são confiáveis em sua essência, mas se aproximam do correto, segundo os membros da equipe.</p>

### Que gráficos podemos fazer?
<p align="justify">&emsp;&emsp;Para tais cruzamentos de dados, o mais interessante seria demonstrar os resultados por meio de tabelas.</p>

| Nome do projeto | Tempo previsto de entrega | Quantidade de Funcionalidades | Média de tempo por funcionalidade | Tamanho da equipe de desenvolvimento |
|:---------------:|:-------------------------:|:-----------------------------:|:----------------:|:---------------------------------:|
| Dra. Luzia | 3 meses | 79 funcionalidades |  26.3 funcionalidades por mês | 6 desenvolvedores |
| Nomos | 2 meses | 20 funcionalidades |  10 funcionalidades por mês | 7 desenvolvedores |

<p align="justify">&emsp;&emsp;Segundo os integrantes, o Nomos foi realizado em menos tempo e possuiu menos funcionalidades registradas pois a equipe muitas vezes realizava diversas funcionalidades dentro de um mesmo <i>merge request</i> e por isso o valor parece ser natural, mas, segundo eles, o número de funcionalidades facilmente seria dobrado em caso do registro correto das mesmas, assim como o projeto Dra. Luzia.</p>

# Analisar
<p align="justify">&emsp;&emsp;Nessa fase é onde são verificadas e analisadas as principais causas dos problemas levantados e todos os dados de projetos obtidos até o momento, dando então, suporte para a geração de uma prospota de melhoria.</p>

### Quais são as causas deste problema?
<p align="justify">&emsp;&emsp;Para encontrar a causa raiz do problema central e ter uma forma que comprove a veracidade desta análise, primeiro levantamos todas as possíveis causas que influenciaram para originar o problema, para tal atividade utilizamos como ferramenta de análise o Diagrama <i>Fishbone</i>, elucidado logo abaixo:</i>

![Diagrama Ishikawa Gerência de Riscos](img/fishbone-riscos.png)
<center>Diagrama de Ishikawa/Fishbone para o problema Gerência de Riscos.</center>


Causa Raiz: **Falta de gerente de riscos**.

### Onde devemos focar nosso esforço?

### Quais pistas foram encontradas?
<p align="justify">&emsp;&emsp;Dentre as causas e os riscos identificados na empresa, o principal problema que afeta diretamente a Gerência de Riscos é a correta gerência de Projetos, visto que, diante dos diversos problemas encontrados que ocasionam o problema na falta de gerência de risco estão diretamente associados à gestão de projetos em geral.</p>

# Propor Melhorias
<p align="justify">&emsp;&emsp;Essa etapa consistem em propor melhorias ou possíveis soluções para mitigar o presente problema relatado, relacionado à Gerência de Riscos.</p>

<p align="justify">&emsp;&emsp;Como identificado, a empresa não realiza atividades de gestão e controle de riscos, o que é bastante crítico no que se diz respeito à projetos de software. Mediante isso, à partir dos problemas identificados, criou-se uma tabela relacionando a causa e uma proposta de ação para minimizar o problema.</p>

| Causa | Ação |
|:-----:|:----:|
| Falta de gerente de riscos | Alocar recursos humanos para ficarem responsáveis para gerenciar os riscos |
| Falta de gerente de projeto | Alocar recursos humanos para gerenciar a equipe |

<p align="jusfity">&emsp;&emsp;Os demais problemas dentro da causa e efeito podem ser solucionados mediante ao controle das duas causas mostradas acima. É possível identificar a importância da correta gestão dessas duas áreas, visto que minimizam massivamente as possíveis ameaças para a empresa e seus projetos.</p>

<p align="justify">&emsp;&emsp;Para visualizar melhor tais soluções propostas, criou-se um modelo _TO-BE_, onde exemplifica um processo que encaixe as soluções propostas.</p>

![Processo TO-BE Riscos](img/processo-riscos.png)
<center>Processo <i>TO-BE</i> proposto.</center>


### Temos as soluções corretas?

<p align="justify">&emsp;&emsp;A ideia proposta visa tentar melhorar ou implantar a gestão de Riscos dentro da Legal Labs, mas dizer que isso solucionará os problemas referentes à má gestão de Riscos é difícil.
A necessidade de um projeto gerenciado, no que diz respeito aos riscos, é de extrema importância e viu-se essa importância em conversa com os desenvolvedores da mesma. Permanecer em um mercado competitivo e em um ambiente de <i>Startup</i> o qual se encontra a Legal Labs, ter um correto controle dos riscos para a empresa é de extrema importância para se manter a frente dos concorrentes e aumentar os níveis de competitividade da empresa, o qual tenta-se preparar a empresa para lidar corretamente com eventuais imprevistos que ocorrem na área de negócios e em um mercado tão instável que é o meio jurídico.</p>

### Como vamos verificar as soluções em ação?

<p align="justify">&emsp;&emsp;Para verificar as soluções em ação a equipe deve coletar algumas informações relevantes para a avaliação da mesma: identificar a recorrência de surgimento de novos riscos; identificar o impacto da aplicação das mudanças; identificar a minimização dos riscos por meio do gerente de riscos.</p>

|Métrica|Descrição|Indicadores|Periodicidade|
|:-----:|:--------|:----------|:-----------:|
| Surgimento de novos riscos. | Identificar a recorrência de surgimento de novos riscos. | "Bom" se não houver novos riscos; "Ruim" se houver riscos. | A cada semana. | 
|Surgimento de mudanças no projeto.|Identificar o impacto da aplicação das mudanças.| "Bom" se não houver impacto; "Médio" se o impacto for controlado. "Ruim" se o impacto não for controlado | A cada semana.|
| Quantidade de riscos. | Identificar a minimização dos riscos por meio do gerente de riscos. | "Bom" para 0 riscos; "Médio" entre 1 e 3; "Ruim" para mais de 3 riscos. | A cada semana |

### As soluções foram implantadas?

<p align="justify">&emsp;&emsp;As soluções não foram implantadas devido ao momento crítico que a organização vive hoje. Ela esta enfrentando uma competição no mercado em que deve demonstrar capacidade de desenvolvimento em pouco tempo. Devido a esse fato, ela não se mostrou aberta a modificar, ou implantar soluções em seu atual processo, já que isso poderia causar uma quebra de cultura ou quebra de ritmo do time. Portanto a organização optou por não adotar as soluções de pronto e esperar por um momento mais calma.</p>

