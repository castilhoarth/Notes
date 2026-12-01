# Traces e logs

- **Distributed tracing:** metodologia de observabilidade que permite que desenvolvedores e equipes de operação visualizem o fluxo completo de uma requisição em um ambiente distribuido
- No New Relic, o rastreamento distribuído é implementado atravpes da coleta e correlção de spans (unidades de trabalho na jornada de um trace)
- A estrutura de um trace é análoga a de uma árvore. O primeiro serviço que recebe a requisição é o root. Cada requisição subsequente gera um span que vai se conectando a oturos até formar uma estrutura hierarquica.
- Duração total do trace, visualização da árvore e outros recursos permitem identificar gargalos de performance
### Categorias de SPAN
- Entry span: primeiro span em um serviço
- Exit span: chamada para fora do processo atual
- In-process span: operação interna ao processo
- Spans que representam chamadas a referência externas são classificados como client spans:
	- Datastore spans
	- External spans
### Sampling e Infinite tracing
* Coleta de tracing pode gerar uma quantidade imensa de dados;
* Para lidar com isso, o New Relic utiliza uma estratégia chamada sampling. Isso consiste em selecionar um subconjunto representativo de traces para análise;
* A estratégia padrão é chamada de _head-based_ sampling. Isso significa que na primeira operação a decisão de persistir ou não o trace é feita;
	* Além disso, conta com um critério de adaptative sampling que ajusta a taxa de amostragem com base no throughput.
* Head-based pode perder traces importantes. Para isso o New Relic conta com uma solução chamada _Infinite Tracing_. Nela, todos os spans são enviados para o _Trace Observer_ - que só depois da conclucão do trace toma a decisão de persistir ou não;
	* Nome dessa estratégia é _Tail Based_
	* Podemos customizar o Trace Observer
	* Deve-se tomar com o custo de Egress para essa estratégia
### Propagação de Contexto
- Para o rastreamento distribuído funcionar é necessário manter a identidade do trace pelos diferentes serviço
- Contexto de trace é um conjunto de metadados que viajam com a requisição e permite que os agentes associem o span ao trace e aos seus parent spans
- Padrão utilizado e **W3C Trace Context**
	- Tem cabeçalhos que trazem esse contexto e outras infos
- Pode-se utilizar cabeçalho proprietário para garantir retrocompatibilidade
### Visualização e análise de traces
- New Relic oferece o trace details UI com três tipos de visualização
	- Timeline
	- Latency
	- Waterfall
- Informações de span ficam guardados no evento _Span_



