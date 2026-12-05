# DSSMV — ProjectReact | Gestão de hortas domésticas

## 1. Contexto, problema e solução

### 1.1. Problema

A gestão de uma horta doméstica envolve diferentes culturas, quantidades de plantas, datas de plantação, condições de cultivo e colheitas. Sem uma ferramenta centralizada, torna-se difícil organizar e consultar estas informações, especialmente quando existem vários espaços de cultivo, como vasos na cozinha, na varanda ou no jardim.

### 1.2. Solução proposta

Desenvolver uma aplicação móvel que permita ao utilizador organizar as suas hortas e gerir plantações associadas a culturas existentes no catálogo da Growstuff. A aplicação permitirá registar, consultar, editar e eliminar plantações e colheitas, acompanhar o progresso temporal das plantações, consultar informações adicionais sobre as culturas e apresentar estatísticas de produção e comparações entre estimativas de desenvolvimento e acontecimentos reais registados.

A aplicação será desenvolvida em JavaScript com React Native, seguindo o padrão arquitetural Flux. A comunicação com o backend externo será realizada através da REST API da Growstuff, utilizando HTTPS e JSON:API. A implementação do padrão arquitetural Flux será realizada através da Context API do React, recorrendo aos hooks useContext e useReducer, seguindo a abordagem apresentada no exemplo HooksToDos, disponibilizado na TP13.

### 1.3. Âmbito

**V1 — Projeto base:** consulta e seleção de hortas existentes; pesquisa e seleção de culturas; CRUD de plantações e colheitas; consulta de informação adicional sobre as culturas; acompanhamento do progresso temporal das plantações; comparação entre estimativas e acontecimentos reais; consulta do histórico e das estatísticas de produção; apresentação gráfica dos dados de colheitas; consulta de uma síntese da atividade de cada horta.

**V2 — Extensões (se houver tempo):** integração de uma segunda REST API, através do serviço RestDB, para permitir a persistência de informação complementar, nomeadamente nomes personalizados de plantações, registos de regas, medições de altura, gestão individual de plantas e históricos de desenvolvimento. A integração encontra-se sujeita a validação técnica.

**V3 — Desenvolvimento futuro:** tradução do catálogo de culturas e pesquisa em português, representação gráfica da disposição física da horta, gestão de vasos e canteiros e recomendações personalizadas de cultivo.

### 1.4. Glossário

| Termo | Equivalente na Growstuff | Definição |
|---|---|---|
| Horta | Garden | Espaço destinado ao cultivo de plantas, como um jardim, uma varanda ou um conjunto de vasos. |
| Cultura | Crop | Produto do cultivo da terra. |
| Plantação | Planting | Conjunto de vegetais plantados num terreno.|
| Colheita | Harvest | Registo da produção obtida de uma plantação numa determinada data. |
| Produção acumulada | — | Soma dos pesos de todas as colheitas associadas a uma plantação. |
| Progresso temporal | — | Proporção do tempo decorrido relativamente à duração estimada de uma plantação. |


## 2. Análise

### 2.1. Atores

| Ator | Descrição |
|---|---|
| Utilizador | Pessoa que pretende gerir uma horta doméstica. |
| Growstuff REST API | Sistema externo que fornece o catálogo de culturas e permite consultar e persistir os dados de cultivo. |


### 2.2. Requisitos funcionais (RF)

| ID | Requisito funcional |
|---|---|
| RF01 | O sistema deve permitir pesquisar e selecionar culturas do catálogo da Growstuff.|
| RF02| O sistema deve permitir consultar e selecionar as hortas existentes do utilizador.|
| RF03 | O sistema deve permitir criar uma plantação numa horta selecionada.  |
| RF04 | O sistema deve permitir consultar as plantações de uma horta e os seus detalhes.|
| RF05 | O sistema deve permitir editar os dados de uma plantação.|
| RF06 | O sistema deve permitir eliminar uma plantação.|
| RF07 | O sistema deve permitir consultar informações sobre uma cultura.|
| RF08| O sistema deve permitir registar uma colheita.                                                                                                                           |
| RF09 | O sistema deve permitir consultar colheitas.                                                                                                         |
| RF10 | O sistema deve permitir consultar estimativas temporais de desenvolvimento disponibilizadas pela API, quando existentes.                                                                                                                                                     |
| RF11 | O sistema deve permitir configurar e atualizar o API Token necessário às operações autenticadas.                                                                                                                                                     |
| RF12 | O sistema deve permitir filtrar as plantações de uma horta pelo seu estado. |
| RF13 | O sistema deve permitir consultar o progresso temporal de uma plantação. |
| RF14 | O sistema deve permitir comparar as estimativas de desenvolvimento com as datas dos acontecimentos reais registados. |
| RF15 | O sistema deve permitir consultar estatísticas de produção de uma plantação. |
| RF16 | O sistema deve permitir visualizar graficamente a produção individual e acumulada das colheitas. |
| RF17 | O sistema deve permitir editar uma colheita. |
| RF18 | O sistema deve permitir eliminar uma colheita. |
| RF19 | O sistema deve permitir indicar a conclusão de uma plantação. |
| RF20 | O sistema deve permitir consultar uma síntese das plantações e da produção de uma horta. |

### 2.3. Requisitos não funcionais (RNF)

| ID | Requisito não funcional |
|---|---|
| RNF01 | A aplicação deve disponibilizar uma interface simples, intuitiva e consistente, facilitando a consulta de informação e a introdução de dados pelo utilizador. |
| RNF02| A aplicação deve prevenir a introdução e submissão de dados inválidos. |
| RNF03 | A aplicação deve tratar dados inválidos, erros de autenticação e falhas de comunicação, sem confirmar operações cujo sucesso não tenha sido confirmado. |
| RNF04 | A aplicação deve minimizar os pedidos redundantes às REST APIs, evitando o carregamento desnecessário de informação e reutilizando os dados previamente obtidos quando estes se mantiverem válidos. |
| RNF05 | O código deve ser organizado e as funcionalidades principais devem ser testadas. |
| RNF06 | A aplicação deve seguir o padrão arquitetural Flux.  |
| RNF07 | A aplicação deve ser desenvolvida em JavaScript com React Native e explorar as quatro operações CRUD através de uma REST API.  |
| RNF08| A comunicação com a Growstuff deve respeitar HTTPS, os endpoints e a estrutura JSON:API documentados.                                                                                                                               |
| RNF09 | O API Token deve ser protegido, não devendo ser incluído no código-fonte, no repositório Git ou em registos de diagnóstico. O mecanismo de armazenamento seguro será definido no design.                                                                                                                               |


### 2.4. Regras de negócio (RN)

| ID | Regra |
|---|---|
| RN01 | Cada plantação deve estar associada a uma única cultura/variedade do catálogo. É permitido criar várias plantações da mesma cultura. |
| RN02 | Cada plantação deve pertencer a uma única horta. |
| RN03 | A quantidade de plantas de uma plantação deve ser um número inteiro estritamente positivo ( N > 0), e terá um limite. |
| RN04 | O utilizador apenas pode modificar ou eliminar recursos para os quais possui autorização. |
| RN05 | A eliminação de uma plantação implica a eliminação de todas as colheitas associadas. |
| RN06 | O progresso temporal estimado, quando apresentado sob a forma de percentagem, deve estar compreendido entre 0% e 100%. |
| RN07 | Ultrapassar a duração prevista de uma plantação não implica a sua conclusão automática. |
| RN08 | As estimativas de desenvolvimento devem ser distinguidas dos acontecimentos reais registados. |
| RN09 | A conclusão de uma plantação deve ser indicada pelo utilizador. |
| RN10 | O peso de uma colheita deve ser estritamente positivo. |
| RN11 | Uma colheita deve estar associada a uma plantação e a sua data não pode anteceder a data de plantação. |
| RN12 | Quando não existirem dados suficientes para apresentar uma estimativa de desenvolvimento, esta deve ser apresentada como indisponível. |

### 2.5. Dados de uma plantação

| Informação | Campo da Growstuff | Obrigatoriedade na aplicação |
|---|---|---|
| Cultura | `relationships.crop` | Obrigatório |
| Horta | `relationships.garden` | Obrigatório |
| Data de plantação | `planted-at` | Obrigatório |
| Quantidade | `quantity` | Obrigatório |
| Observações | `description` | Opcional |
| Exposição solar | `sunniness` | Opcional |
| Origem da plantação | `planted-from` | Opcional |

A obrigatoriedade dos campos foi definida de acordo com os requisitos da aplicação. Os valores aceites pela Growstuff para os atributos `sunniness` e `planted-from` serão confirmados antes da implementação.

As estimativas de desenvolvimento fornecidas pela API serão apresentadas como valores de referência, uma vez que o desenvolvimento de uma planta depende de vários fatores, incluindo as condições de cultivo e a origem da plantação.

### 2.6. UC01 — Registar plantação

![SSD do UC01](diagramas/svg/UC01-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição| Adicionar uma plantação a uma horta do utilizador. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição| O utilizador tem um API Token configurado e, pelo menos, uma horta disponível. |
| Pós-condição | Uma nova plantação encontra-se registada na horta selecionada. |

**Fluxo principal**

1. O utilizador seleciona uma horta.
2. O utilizador solicita o registo de uma plantação.
3. O sistema solicita a identificação da cultura.
4. O utilizador pesquisa uma cultura.
5. O sistema apresenta uma lista das culturas correspondentes à pesquisa, obtidas através da API da Growstuff.
6. O utilizador seleciona a cultura pretendida.
7. O sistema solicita os dados da plantação.
8. O utilizador introduz ou altera os dados.
9. O sistema atualiza a disponibilidade da ação de confirmação de acordo com a validade dos dados.
10. O utilizador confirma a criação da plantação.
11. O sistema tenta registar a plantação através da API da Growstuff.
12. O sistema informa o utilizador de que a plantação foi criada com sucesso.

**Fluxo alternativo**

13. Falha no registo da plantação: o sistema informa o utilizador de que não foi possível confirmar a criação da plantação.

**Observações**

Quando nenhuma cultura é encontrada, o sistema apresenta uma lista vazia e permite repetir a pesquisa. Uma pesquisa sem resultados não constitui um erro.

A interface gráfica deverá prevenir a introdução e submissão de dados inválidos através de restrições nos campos de entrada. Independentemente dessas restrições, os dados deverão ser validados antes de serem enviados à API.

**Diagramas:** `UC01-CreatePlanting.puml` e `SSD-UC01-CreatePlanting.puml`.


### 2.7. UC02 — Listar plantações

![SSD do UC02](diagramas/svg/UC02-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Mostrar a lista de plantações pertencentes a uma horta específica. |
| Ator principal| Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador tem, pelo menos, uma horta disponível. |
| Pós-condição | As plantações são listadas em correspondência com a horta e o filtro selecionados. |

**Fluxo principal**

1. O utilizador seleciona uma horta.
2. O sistema obtém as plantações da horta através da API da Growstuff.
3. O sistema mostra a lista de plantações.

**Fluxo adicional**

4. O utilizador seleciona um filtro.
5. O sistema mostra as plantações correspondentes.

**Fluxo opcional**

4. O utilizador seleciona um filtro.
5. O sistema apresenta as plantações correspondentes.

**Fluxo alternativo**

6. Falha na obtenção das plantações: o sistema informa o utilizador de que não foi possível obter os dados.

**Observações**

Os filtros disponíveis são Todos, Ativos e Terminados, sendo Todos o filtro predefinido.

O utilizador pode alterar o filtro repetidamente.

Quando não existirem plantações correspondentes à horta e ao filtro selecionados, o sistema apresenta uma lista vazia. Esta situação não constitui um erro.


### 2.8. UC03 — Consultar detalhes de uma plantação

![SSD do UC03](diagramas/svg/UC03-SSD.svg)

### 2.9. UC04 — Editar plantação
### 2.10. UC05 — Eliminar plantação
### 2.11. UC06 — Registar colheita
### 2.12. UC07 — Consultar histórico e estatísticas de colheitas
### 2.13. UC08 — Editar colheita
### 2.14. UC09 — Eliminar colheita

## 3. Validação técnica da REST API

Testes manuais realizados através do Windows PowerShell 5.1, utilizando um API Token e uma horta de teste.

| Operação | Resultado observado |
|---|---|
| GET `/api/v1/crops/search?term=tomato` | Catálogo consultado com sucesso. |
| POST `/api/v1/gardens` | Horta de teste criada com sucesso; autenticação de escrita validada. |
| POST `/api/v1/plantings` | Plantação de cinco tomateiros Cherry criada com sucesso. |
| GET `/api/v1/plantings/{id}` | Plantação consultada após criação. |
| PATCH `/api/v1/plantings/{id}` | Quantidade alterada de cinco para sete plantas. |
| DELETE `/api/v1/plantings/{id}` | Eliminação validada através dos códigos HTTP 204 e 404 em pedidos de teste. |
| POST `/api/v1/harvests` | Duas colheitas associadas a uma plantação registadas com sucesso. |
| GET `/api/v1/harvests?filter[planting_id]={id}` | Colheitas de uma plantação consultadas com sucesso. |
| PATCH `/api/v1/harvests/{id}` | Peso e data de uma colheita alterados com sucesso. |
| DELETE `/api/v1/harvests/{id}` | Eliminação individual observada através da atualização dos dados da plantação. |
| Normalização do peso | O atributo `si-weight` devolve o peso em quilogramas sob a forma de um valor numérico. |
| Produção acumulada | Soma dos pesos das colheitas validada através do PowerShell. |
| Atualização das datas de colheita | Atualização automática das datas da primeira e última colheitas após registo, edição e eliminação. |
| Eliminação em cascata | A eliminação de uma plantação eliminou automaticamente as duas colheitas associadas. |

Os testes realizados demonstraram o suporte das operações CRUD sobre os recursos `Planting` e `Harvest`.

Foi também validada a eliminação em cascata das colheitas associadas a uma plantação e a atualização automática das datas da primeira e última colheitas.

As respostas aos pedidos GET e PATCH apresentaram relações com ligações para os recursos associados, enquanto as respostas aos pedidos POST incluíram também identificadores em objetos `data` e, em determinados casos, recursos associados no array `included`. Estas diferenças deverão ser consideradas na implementação.

## 4. Próximos passos

Falta consolidar os restantes casos de uso e SSDs, finalizar o modelo de domínio e definir o design de Flux a partir dos exemplos disponíveis a partir do Moodle, bem como validar a gestão de colheitas.

**Referências:** enunciado `ProjectReact.pdf`; exemplo de análise e design `TP_SchoolDoc.pdf`; documentação Swagger da Growstuff: https://www.growstuff.org/api-docs/index.html.
