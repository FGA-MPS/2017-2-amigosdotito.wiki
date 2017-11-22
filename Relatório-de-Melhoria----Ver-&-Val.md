# Introdução
<p align="justify">&emsp;&emsp;Este presente documento tem como objetivo explanar sobre a aplicação da metodologia DMAIC sobre a <i>StartUp</i> Legal Labs, mais precisamente na área interna de verificação e validação de <i>software</i> com base na aplicação do método SCAMPI.</p>

# Definir
<p align="justify">&emsp;&emsp;Essa etapa tem o objetivo principal de definir e tomar nota dos passos que são tomados atualmente pela organização em questão, de forma a conhecer e entender melhor o que pode estar de errado no processo da empresa <a href="#referencias">[1, 2]</a>. Para atingir tal objetivo é comum tentar responder algumas questões, assim como, desenvolver um processo "<i>As-Is</i>".</p>

### Qual o problema?
<p align="justify">&emsp;&emsp;Como foi apresentado no <a href="https://github.com/FGA-MPS/2017-2-amigosdotito/wiki/Termo-de-Abertura">Termo de Abertura</a>, o problema geral da organização, na área de verificação e validação, é a <b>falta de planejamento de qualidade e testes em geral</b>.</p>

### Qual o escopo?
<p align="justify">&emsp;&emsp;Para responder tal questão foi modelado junto a empresa um mapeamento do processo "<i>As-Is</i>", onde alguns pontos problemáticos foram encontrados.</p>

![Processo As-Is de Ver&Val](img/verival-asis.png)
<center>Fonte: Autoral</center>

<p align="justify">&emsp;&emsp;Tal processo se inicia quando um desenvolvedor responsável pela funcionalidade sendo implementada a julga como finalizada. Então sua primeira tarefa é encerrar sua "<i>issue</i>" e abrir um "<i>merge request</i>", para que então a funcionalidade seja verificada em pares pelos demais desenvolvedores. Uma vez verificada pelo método de pares, é dado uma decisão sobre o encontro de erros ou não, caso seja positiva a funcionalidade deve ser retomada e corrigida, iniciando novamente o processo. Caso contrário, a funcionalidade entregue é validada juntamente com o cliente, que então decide se a funcionalidade está em conformidade com o esperado em um primeiro momento. Uma vez a funcionalidade aceita ela é integrada a raiz do projeto, caso contrário deve ser retomada a correção e consequentemente o início do processo.</p>

<p align="justify">&emsp;&emsp;Esse processo tem dois pontos interessantes a serem anotados: ele demanda muito da presença constante do cliente para entregas, assim como demanda muito tempo para correção de erros encontrados na validação. Outro ponto é a falta de testes automatizados antes de integrar a nova funcionalidade ao projeto, já que a verificação em pares é apenas humana, sem interferência de ferramentas. Ambos os pontos se encaixam na definição do problema encontrado <a href="#qual-o-problema">anteriormente</a>.</p>

### Quais métricas são importantes?
As métricas importantes adotadas para esta área foram duas:
1. O número de defeitos no sistema;
  - Visto que a verificação de uma nova funcionalidade é feita apenas por revisão, assim como a validação com o Cliente.
2. Tempo de integração de uma funcionalidade, a partir do momento de dada como encerrada.
  - Dado que, a revisão é feita por qualquer outro desenvolvedor que não tenha produzido a funcionalidade e que muitas das funcionalidades feitas são de tamanho consideravel, muitas vezes o tempo de integração de uma nova funcionalidade se torna um impecilho para o cliente.
3. Cobertura de código.
  - Porcentagem de linhas de código testado.

### Quem são as partes interassadas?

| Interessado  | Descrição  | Expectativa  | Responsabilidades  |
|---|---|---|---|
| Desenvolvedores  | Desenvolvedores da <i>startup Legal Labs.</i>  |  Melhoria na produtividade e na qualidade de desenvolvimento. |  Seguir as melhorias propostas. |
| Cliente  | Parte que valida o _software_ a partir de suas necessidades.  |  Melhoria na qualidade e conformidade do sistema. |  Validar o software a partir de suas necessidades. |


# Mensurar
Nessa fase tem como objetivo coletar dados e fatos sobre o escopo do problema [[2]](#referencias).

### Quais dados estão disponíveis?
<p align="justify">&emsp;&emsp;Como na organização não é feita quaisquer coleta de métricas, não foi possível utilizar dados históricos precisos para ser feita a análise, dessa forma os dados confiáveis utilizados foram coletados pela equipe de melhoria junto a organização, para esta etapa.</p>

<p align="justify">&emsp;&emsp;Para a coleta dos dados sobre o tempo de integração foram analisados os registros de abertura de <i>merge requests</i>, atos de intergração e contabilizada a sua diferença. A planilha de coleta pode ser verificada <a href="https://docs.google.com/spreadsheets/d/1iw8ngP17SlFqgO3IVwbVu1SH_fjlz0l6Azl9DRetRRw/edit?usp=sharing">aqui</a>.</p>

<p align="justify">&emsp;&emsp;Para a coleta de defeitos no sistema cogitou-se a possibilidade de retomar pontos no sistema onde se teve cada acréscimo de funcionalidade e reavaliar o sistema junto ao cliente. Porém essa estratégia tomaria muito tempo, recurso que o cliente não possuia. Dessa forma, a técnica utilizada para a coleta dessa métrica foi escolher 3 funcionalidades críticas para realizar uma reavaliação com o cliente, após o ponto de integração dessas funcionalidades.</p>


### O dado é preciso?
<p align="justify">&emsp;&emsp;Apenas os dados coletados pela equipe de melhoria podem ser ditos confiáveis, já que não há controle ou coleta de métricas por parte da organização. Porém, mesmo com essa afirmação não podemos garantir que todas as coletas sobre números de defeitos foram suficientes para expor todas as ocorrencias, já que a coleta foi feita de forma informal e rápida com a organização, uma vez que ela não dispunha de muito tempo livre.</p>

### Que gráficos podemos fazer?

<p align="justify">&emsp;&emsp;Para a área de verificação e validação foi possível coletar os dados de cada métrica juntamente com a equipe de desenvolvimento da <i>StartUp</i> e seu Cliente. Dessa forma conseguiu-se criar três gráficos, o primeiro sendo a análise do tempo de integração de 81 funcionalidades, durante o período de 7 meses.</p>

![Tempo de integração](img/tempo_integracao.png)
<center>Tempo de integração coletado para 81 funcionalidades integradas.</center></br>

<p align="justify">&emsp;&emsp;O segundo gráfico é referente à contagem de ocorrências sobre o tempo de integração, onde pode-se verificar que existem 44 ocorrências de integração que duraram até 2 dias e 37 que duraram mais que isso, o que contabiliza 45% do total de funcionalidades.</p>

![Histograma do tempo de integração](img/histograma_tempo_integracao.png)
<center>Contagem do tempo de integração coletado.</center></br>

<p align="justify">&emsp;&emsp;O terceiro gráfico construído foi de acordo com a primeira métrica (quantidade de defeitos no sistema), onde, devido a intempestividades foi possível coletar dados apenas de 3 pontos do sistema, os quais possuiam a integração das funcionalidades mais críticas.</p>

![Funcionalidades críticas](img/funcionalidades_criticas.png)
<center>Quantidade de defeitos por funcionalidade crítica.</center></br>

# Analisar
<p align="justify">&emsp;&emsp;Nessa fase é onde são verificadas e analisadas as principais causas dos problemas levantados e todos os dados de projetos obtidos até o momento, dando então, suporte para a geração de uma prospota de melhoria.</p>

### Qual é a causa raiz do problema ? Ela foi verificada ?
<p align="justify">&emsp;&emsp;Para encontrar a causa raiz do problema central e ter uma forma que comprove a veracidade desta análise, primeiro levantamos todas as possíveis causas que influenciaram para originar o problema, para tal atividade utilizamos como ferramenta de análise o Diagrama Fishbone, elucidado logo abaixo:</p>

![Diagrama Ishikawa Ver & Val](img/fishbone_verival.png)
<center>Diagrama de Ishikawa/Fishbone para o problema de Ver. & Val.</center></br>

Causa Raiz: **Falta de gerente de projeto**.

<p align="justify">&emsp;&emsp;O diagrama pôde ser elaborada partir de um pequeno <i>brainstorming</i>, onde foram definidas todas as áreas que estavam mais cotadas a influenciarem a área de Ver. & Val. Cada causa levantada dentro de cada vertente do diagrama foi destrinchada utilizando-se do método 5 Why's. Felizmente cada causa teve no máximo 2 níveis, sendo assim, houve maior facilidade na busca de uma causa raiz.</p>

<p align="justify">&emsp;&emsp;Ao final do desenho do diagrama, foi analisadas as causas identificadas e verificou-se que o tema "falta de um gerente de projeto capacitado" surgiu diversas vezes ao longo do <i>brainstorming</i>. Dessa, forma identificou-se essa causa como a causa raiz do problema.</p>

### Onde deveriamos focar nossos esforços?

<p align="justify">&emsp;&emsp;Para identificarmos onde os esforços deveriam ser focados, utilizamos como base as causas encontradas no diagrama de <i>Ishikawa</i> para realizar a contagem de causas influenciadoras no problema e construir um diagrama de Pareto. Onde, podemos verificar qual área mais afeta o nosso problema. Dessa forma, pode-se ver que a área de 'Método' é responsável por quase 36% de todas as causas, somando com a área de tempo, contabiliza mais da metade das causas.</p>

![Diagrama de Pareto Ver & Val](img/diagrama_pareto_verival.png)
<center>Diagrama de Pareto.</center></br>

### Que pistas foram descobertas?

<p align="justify">&emsp;&emsp;Com as causas levantadas para o problema em questão, foi visto que tanto a área de Método, quanto a de Tempo, necessitam de atenção urgente, porém a nível de foco é melhor atacar primeiramente a área de Método, após a resolução da causa raiz identificada. Sendo que a causa raiz, "Falta de gerente de projeto" é relativamente simples de se solucionar para esse problema, que apesar de se mostrar ser uma ação que pode prejudicar a <i>StartUp</i> ainda em seus primeiros passos, pode significar um passo para a melhora de seu produto e satisfação de seus clientes.</p>

# Propor Melhorias

Essa etapa é onde soluções são criadas e testadas utilizando de técnicas validadas.

<p align="justify">&emsp;&emsp;Para os problemas encontrados, criou-se uma tabela onde pôde-se explicitar ações para mitigar as causas identificadas.</p>

|Causa|Ação|
|:---:|:--|
|Falta de gerente de projeto. |Buscar por meio do time se alguém possui contato de um gerente para suprir a necessidade. Caso não exista essa possibilidade abrir uma chamada pública para o cargo de gerente de projetos de software.|
|Equipe submissa.|Diminuir a influência do CEO sobre o time, sendo que as ordens e pedidos sejam filtrados pelo gerente. Criar dinâmicas em que o time tenha que tomar decisões juntamente com a liderança da organização.|
|CEO sem experiência em software.|Para essa causa, podemos sugerir uma capacitação ou aconselhamento para o CEO, uma vez que experiência em uma área não é algo rápido de se mitigar.|
|Falta de adesão ao processo. |Time, juntamente com o gerente, criar medidas de engajamento para motivar o time a aderir ao processo. Entrar em acordo com o CEO/Cliente e gerente para que o time tenha momentos para lidar com mudanças de requisitos e validação de funcionalidades.|
|Sem metodologia definida.|Definir uma metodologia híbrida que se ajuste as necessidades da _StartUp_. Uma sujestão é a utilização do _Lean StartUp_ juntamente com características do _Scrum_ para gerencia.|
|Sem testes automatizados.|Implementar testes automatizados utilizando a ferramenta [`Ava`](https://github.com/avajs/ava), para testar código escrito em `javascript` (principal linguagem utilizada na empresa), juntamente com a ferramenta [`nyc`](https://github.com/istanbuljs/nyc), para coleta de cobertura de código.|
|Requisitos mal definidos.|Criação de um processo que defina tarefas especificas para engenharia de requisitos.|
|Desenvolvimento de MVPs.|Por isso ser uma característica intrínseca do ambiente de _StartUp_ jovem, deve-se adequar um processo para que comporte essa característica.|

Para visualizar melhor tais soluções propostas, criou-se um modelo _TO-BE_, onde exemplifica um processo que encaixe as soluções propostas.

![Processo TO-BE Ver & Val](img/verival-tobe.png)
<center>Processo <i>TO-BE</i> proposto.</center>

<p align="justify">&emsp;&emsp;O processo <i>TO-BE</i> proposto se inicia com a tarefa de execução de testes automatizados para garantir a conformidade da nova funcionalidade com o sistema por completo. Dessa forma se erros forem encontrados deve-se retomar ao processo de desenvolvimento, onde os erros devem ser encontrados e corrigidos. Caso contrário, a <i>issue</i> é encerrada e então a funcionalidade é verificada, tanto pelo gerente de projeto, quanto por pares do time de desenvolvimento. Uma vez verificada a funcionalidade ela é validada apenas se não existir a ocorrência de erros, caso contrário é enviada de volta para o desenvolvedor para correção. Verificada a entrega, ela é então validada junto ao cliente que decide se a funcionalidade está de acordo com as especificações propostas. Uma vez validada, a funcionalidade então é integrada ao código raiz do sistema, que é então verificado pelo gerente, onde caso ocorram erros no sistema, que não foram apontados nos testes automatizados, é reportado o erro e finalizado o processo.</p>

### Temos as soluções corretas?

<p align="justify">&emsp;&emsp;Segundo trabalhos na área <a href="#referencias">[3, 4, 5]</a>, um gerente de projeto é de suma importância para a sobrevência de uma empresa e sua vantagem competitiva no mercado. Para o contexto proposto a importância de um gerente de projeto está mais ligada com em organizar e direcionar a equipe para seguir um processo de desenvolvimento de software a ser proposto, focado mais em dar suporte ao time para solucionar as causas identificadas.</p>

### Como vamos verificar as soluções em ação?

<p align="justify">&emsp;&emsp;Para a verificação das soluções implantadas foi acordado que a equipe de melhoria estaria presente periodicamente para coletar as métricas propostas e acompanhar o desenvolvimento da organização. Para elucidar melhor tal proposta criou-se a tabela abaixo para explicar cada métrica e como será feito o procedimento de coleta e acompanhamento para cada.</p>

|Métrica|Descrição|Indicadores|Periodicidade|
|:-----:|:--------|:----------|:-----------:|
|Número de defeitos no sistema.|Quantidade de defeitos encontrados no sistema.|Até 1 grave, 2 médias, 3 leves ou 4 no total (bom); Até 2 graves, 3 médias, 4 leves ou 5 no total (regular); Maior ou igual a 3 graves, 4 médias, 5 leves ou 6 no total (ruim);   |Após cada integração de uma nova funcionalidade.|
|Tempo de integração de uma funcionalidade.|Tempo contado a partir do momento da funcionalidade dada como encerrada.|Até 48 horas (bom); Até 120 horas (regular); Mais de 120 horas (ruim).|Após a aceitação de cada nova funcionalidade.|
|Cobertura de código.|Porcentagem de linhas de código testada.|Mínimo de 70%.|Após qualquer adição de código novo na raiz do projeto.|

<p align="justify">&emsp;&emsp;Dessa forma, tais atividades serão executadas, pelo time de melhoria, em um processo em que primeiramente as medições seram realizadas e então um relatório será confeccionado e caso não haja mudanças positivas significativas, o time de melhoria irá então analisar as melhorias propostas e ajusta-las, renovando o processo <i>TO-BE</i>. Caso contrário, caso haja mudanças positivas significativas, o time irá entregar o relatório e métricas a organização para análise interna deles.</p>


### As soluções foram implantadas?

<p align="justify">&emsp;&emsp;As soluções não foram implantadas devido ao momento crítico que a organização vive hoje. Ela esta enfrentando uma competição no mercado em que deve demonstrar capacidade de desenvolvimento em pouco tempo. Devido a esse fato, ela não se mostrou aberta a modificar, ou implantar soluções em seu atual processo, já que isso poderia causar uma quebra de cultura ou quebra de ritmo do time. Portanto a organização optou por não adotar as soluções de pronto e esperar por um momento mais calma.</p>


# Referências

- [1] P. Dandurand, "Applying the DMAIC Steps to Process Improvement Projects – The IIL Blog", Blog.iil.com, 2016. [Online]. Available: [https://blog.iil.com/applying-the-dmaic-steps-to-process-improvement-projects/](https://blog.iil.com/applying-the-dmaic-steps-to-process-improvement-projects/). [Accessed: 18- Nov- 2017].
- [2] R. Chandel and S. Kumar, "Productivity Enhancement Using DMAIC Approach: A Case Study", International Journal of Enhanced Research in Science, Technology & Engineering, vol. 5, no. 1, pp. 112-116, 2016.
- [3] Rabechini Junior, Roque, and Marly Monteiro de Carvalho. "Perfil das competências em equipes de projetos." RAE-eletrônica 2.1 (2003).
- [4] Russo, Rosaria de Fatima Segger Macri. Tendência empreendedora do gerente de projeto: importância para o sucesso dos projetos. Diss. Universidade de São Paulo, 2007.
- [5] Robic, André Ricardo, and Roberto Sbragia. "Sucesso em projetos de informatização: critérios de avaliação e fatores condicionantes." Economia & Empresa 2.3 (1995): 4-16.

# Anexos

Todos os gráficos e dados coletados podem ser verificados na planilha do time de melhoria [disponível no Google Drive](https://docs.google.com/spreadsheets/d/1iw8ngP17SlFqgO3IVwbVu1SH_fjlz0l6Azl9DRetRRw/edit?usp=sharing).
