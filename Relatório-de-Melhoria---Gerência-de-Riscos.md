# Introdução
Este presente documento tem como objetivo explanar sobre a aplicação da metodologia DMAIC sobre a _StartUp_ Legal Labs, mais precisamente na área interna de Gerência de Riscos.

# Definir
Essa etapa tem o objetivo principal de definir e tomar nota dos passos que são tomados atualmente pela organização em questão, de forma a conhecer e entender melhor o que pode estar errado no processo da empresa que possam estar ocasionando riscos e como esses riscos devem ser geridos.

### Qual o problema?
Como foi apresentado no [Termo de Abertura](https://github.com/FGA-MPS/2017-2-amigosdotito/wiki/Termo-de-Abertura), os problemas gerais da organização, na área de riscos do projeto, são: a **falta de dinheiro para monetizar o valor do projeto na fase inicial da Startup, falha nos processos de desenvolvimento de software; projetos feitos às pressas com desenvolvimento rápido e sem metodologia; produto desenvolvido pode não sustentar os custos dos projetos; gerência de equipe não é suficiente; queda nos níveis de qualidade do produto devido à não utilização de metodolodias apropriadas para o desenvolvimento de softwares; necessidade do contexto é muito ampla.**.

### Qual o escopo?
A empresa não possui nenhuma Gerência de Riscos implantada e por isso não possui escopo definido.

### Quais as métricas importantes?
As métricas importantes adotadas para esta área foram duas:
1. O tempo para a entrega do projeto a partir do escopo do mesmo a ser entregue;
2. Número de alterações nos requisitos no tempo da entrega do produto;

### Quem são as partes interassadas?
| Interessado  | Descrição  | Expectativa  | Responsabilidades  |
|---|---|---|---|
| Desenvolvedores  | Desenvolvedores da <i>startup Legal Labs.</i>  |  Gerência da equipe e riscos. |  Seguir as melhorias propostas. |


# Mensurar
Nessa fase tem como objetivo coletar dados e fatos sobre o escopo do problema.

### Quais dados estão disponíveis?
omo na organização não é feita quaisquer coleta de métricas, não foi possível utilizar dados históricos precisos para ser feita a análise, dessa forma os dados confiáveis utilizados foram coletados pela equipe de melhoria junto a organização, para esta etapa.

Para a coleta dos dados sobre o tempo de integração foram analisados os registros de abertura de merge requests, atos de intergração e contabilizada a sua diferença. A planilha de coleta pode ser verificada [aqui](https://docs.google.com/spreadsheets/d/1iw8ngP17SlFqgO3IVwbVu1SH_fjlz0l6Azl9DRetRRw/edit).
Um outro dado a ser utilizado foi o tempo para a implementação de um Mínimo Produto Viável até a entrega e/ou apresentação para os possíveis clientes. Esse dado foi coletado de maneira subjetiva, por meio de uma breve entrevista com um de seus desenvolvedores.

### O dado é preciso?
Os dados correspondentes aos _merge_ _requests_ realizados pela equipe são confiáveis e podem se dizer precisos. O dado referente ao tempo, exato, desde a criação do projeto até o dia de sua entrega não são confiáveis em sua essência, mas se aproximam do correto, segundo os membros da equipe.

### Que gráficos podemos fazer?
Para tais cruzamentos de dados, o mais interessante seria demonstrar os resultados por meio de tabelas.

| Nome do projeto | Tempo previsto de entrega | Quantidade de Funcionalidades | Média de tempo por funcionalidade | Tamanho da equipe de desenvolvimento |
|:---------------:|:-------------------------:|:-----------------------------:|:----------------:|:---------------------------------:|
| Dra. Luzia | 3 meses | 79 funcionalidades |  26.3 funcionalidades por mês | 6 desenvolvedores |
| Nomos | 2 meses | 20 funcionalidades |  10 funcionalidades por mês | 7 desenvolvedores |

Segundo os integrantes, o Nomos foi realizado em menos tempo e possuiu menos funcionalidades registradas pois a equipe muitas vezes realizava diversas funcionalidades dentro de um mesmo _merge_ _request_ e por isso o valor parece ser natural, mas, segundo eles, o número de funcionalidades facilmente seria dobrado em caso do registro correto das mesmas, assim como o projeto Dra. Luzia.

# Analisar
Nessa fase é onde são verificadas e analisadas as principais causas dos problemas levantados e todos os dados de projetos obtidos até o momento, dando então, suporte para a geração de uma prospota de melhoria.

### Quais são as causas deste problema?
Para encontrar a causa raiz do problema central e ter uma forma que comprove a veracidade desta análise, primeiro levantamos todas as possíveis causas que influenciaram para originar o problema, para tal atividade utilizamos como ferramenta de análise o Diagrama Fishbone, elucidado logo abaixo:

### Onde devemos focar nosso esforço?
### Quais pistas foram encontradas?
Dentre as cusas e os riscos identificados na empresa, o principal problema que afeta diretamente a Gerência de Riscos é a correta gerência de Projetos, visto que, diante dos diversos problemas encontrados que ocasionam o problema na falta de gerência de risco estão diretamente associados à gestão de projetos em geral.

# Propor Melhorias
Essa etapa consistem em propor melhorias ou possíveis soluções para mitigar o presente problema relatado, relacionado à Gerência de Riscos.

Como identificado, a empresa não realiza atividades de gestão e controle de riscos, o que é bastante crítico no que se diz respeito à projetos de software. Mediante isso, à partir dos problemas identificados, criou-se uma tabela relacionando a causa e uma proposta de ação para minimizar o problema.

| Causa | Ação |
|:-----:|:----:|


### Do we have the right solutions?
A ideia proposta visa tentar melhorar ou implantar a gestão de Riscos dentro da Legal Labs, mas dizer que isso solucionará os problemas referentes à má gestão de Riscos é difícil.
A necessidade de um projeto gerenciado, no que diz respeito aos riscos, é de extrema importância e viu-se essa importância em conversa com os desenvolvedores da mesma. Permanecer em um mercado competitivo e em um ambiente de _Startup_ o qual se encontra a Legal Labs, ter um correto controle dos riscos para a empresa é de extrema importância para se manter a frente dos concorrentes e aumentar os níveis de competitividade da empresa, o qual tenta-se preparar a empresa para lidar corretamente com eventuais imprevistos que ocorrem na área de negócios e em um mercado tão instável que é o meio jurídico.

### How will we verify the solutions work?

### Have the solutions been piloted?
As soluções não foram implantadas devido ao momento crítico que a organização vive hoje. Ela esta enfrentando uma competição no mercado em que deve demonstrar capacidade de desenvolvimento em pouco tempo. Devido a esse fato, ela não se mostrou aberta a modificar, ou implantar soluções em seu atual processo, já que isso poderia causar uma quebra de cultura ou quebra de ritmo do time. Portanto a organização optou por não adotar as soluções de pronto e esperar por um momento mais calma.

