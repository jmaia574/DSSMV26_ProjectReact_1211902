# DSSMV — ProjectReact | Gestão de hortas domésticas

## 1. Contexto, problema e solução

### 1.1. Problema

A gestão de uma horta doméstica envolve diferentes culturas, quantidades de plantas, datas de plantação, condições de cultivo e colheitas. Sem uma ferramenta centralizada, torna-se difícil organizar e consultar estas informações, especialmente quando existem vários espaços de cultivo, como vasos na cozinha, na varanda ou no jardim.

### 1.2. Solução proposta

Desenvolver uma aplicação móvel que permita ao utilizador gerir as suas hortas, plantações e colheitas, recorrendo ao catálogo de culturas da Growstuff. A aplicação permitirá acompanhar o progresso temporal das plantações, consultar informações adicionais sobre as culturas, analisar estatísticas de produção e comparar estimativas de desenvolvimento com acontecimentos reais registados.

A aplicação será desenvolvida em JavaScript com React Native, seguindo o padrão arquitetural Flux. A comunicação com o backend externo será realizada através da REST API da Growstuff, utilizando HTTPS e JSON:API. A implementação do padrão arquitetural Flux será realizada através da Context API do React, recorrendo aos hooks useContext e useReducer, seguindo a abordagem apresentada no exemplo HooksToDos, disponibilizado na TP13.

### 1.3. Âmbito

**V1 — Projeto base:** configuração persistente das credenciais de acesso à Growstuff; CRUD de hortas, plantações e colheitas; pesquisa e seleção de culturas; consulta de informação adicional sobre as culturas; acompanhamento do progresso temporal das plantações; comparação entre estimativas e acontecimentos reais; consulta do histórico e das estatísticas de produção; representação gráfica da produção e consulta de uma síntese interativa da atividade de cada horta.

**V2 — Extensões (se houver tempo):** catálogo de culturas existentes na Growstuff; integração de uma segunda REST API, através do serviço RestDB, para permitir a persistência de informação complementar, nomeadamente nomes personalizados de plantações, registos de regas, medições de altura, gestão individual de plantas e históricos de desenvolvimento. A integração encontra-se sujeita a validação técnica.

**V3 — Desenvolvimento futuro:** tradução do catálogo de culturas e pesquisa em português e alemão; representação gráfica da disposição física da horta; gestão de vasos e canteiros; recomendações personalizadas de cultivo; transferência de colheitas entre plantações; transferência de plantações entre hortas; adaptação do calendário de colheitas às etapas reais de desenvolvimento.
### 1.4. Glossário

| Termo | Equivalente na Growstuff | Definição |
|---|---|---|
| Horta | Garden | Espaço destinado ao cultivo de plantas, como um jardim, uma varanda ou um conjunto de vasos. |
| Cultura | Crop | Produto do cultivo da terra. |
| Plantação | Planting | Conjunto de vegetais plantados num terreno. (No contexto da aplicação, uma plantação tem de ser constituída por uma ou mais plantas da mesma cultura, independentemente de estas se encontrarem num terreno, canteiro ou vaso.) |
| Colheita | Harvest | Registo da produção obtida de uma plantação numa determinada data. |
| Produção acumulada | — | Soma dos pesos conhecidos de todas as colheitas associadas a uma plantação ou a uma horta.|
| Progresso temporal | — | Proporção do tempo decorrido relativamente à duração estimada de uma plantação. |
| Membro | Member | Utilizador registado na Growstuff ao qual estão associadas as hortas. |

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
| RF11 | O sistema deve permitir configurar e alterar as credenciais de acesso à Growstuff, recuperar a configuração de forma persistente e remover o API Token guardado. |
| RF12 | O sistema deve permitir filtrar as plantações de uma horta pelo seu estado. |
| RF13 | O sistema deve permitir consultar o progresso temporal de uma plantação. |
| RF14 | O sistema deve permitir comparar as estimativas de desenvolvimento com as datas dos acontecimentos reais registados. |
| RF15 | O sistema deve permitir consultar estatísticas de produção de uma plantação ou de uma horta. |
| RF16 | O sistema deve permitir visualizar graficamente a produção por colheita, por cultura e a evolução da produção acumulada. |
| RF17 | O sistema deve permitir editar uma colheita. |
| RF18 | O sistema deve permitir eliminar uma colheita. |
| RF19 | O sistema deve permitir indicar a conclusão de uma plantação, o respetivo resultado e a sua reativação. |
| RF20 | O sistema deve permitir consultar uma síntese das plantações e da produção de uma horta. |
| RF21 | O sistema deve permitir registar novas hortas. |
| RF22 | O sistema deve permitir editar o nome de uma horta existente. |
| RF23 | O sistema deve permitir eliminar uma horta existente. |


### 2.3. Requisitos não funcionais (RNF)

| ID | Requisito não funcional |
|---|---|
| RNF01 | A aplicação deve disponibilizar uma interface simples, intuitiva e consistente, facilitando a consulta de informação e a introdução de dados pelo utilizador. |
| RNF02 | A aplicação deve prevenir a introdução e submissão de dados inválidos através das restrições da interface gráfica e validar os dados antes do seu envio à API. |
| RNF03 | A aplicação deve tratar dados inválidos, erros de autenticação e falhas de comunicação, sem confirmar operações cujo sucesso não tenha sido confirmado. |
| RNF04 | A aplicação deve minimizar os pedidos redundantes às REST APIs, evitando o carregamento desnecessário de informação e reutilizando os dados previamente obtidos quando estes se mantiverem válidos. A informação apresentada deve permanecer consistente após operações de criação, atualização ou eliminação de registos. |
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
| RN03 | Ao registar uma plantação ou alterar a sua quantidade, o número de plantas deve ser um inteiro compreendido entre 1 e 25, inclusive. |
| RN04 | O utilizador apenas pode modificar ou eliminar recursos para os quais possui autorização. |
| RN05 | A eliminação de uma plantação implica a eliminação de todas as colheitas associadas. |
| RN06 | O progresso temporal estimado, quando apresentado sob a forma de percentagem, deve estar compreendido entre 0% e 100%. |
| RN07 | Ultrapassar a duração prevista de uma plantação não implica a sua conclusão automática. |
| RN08 | As estimativas de desenvolvimento devem ser distinguidas dos acontecimentos reais registados. |
| RN09 | A conclusão de uma plantação deve ser indicada pelo utilizador, incluindo a data e o resultado da conclusão. A data de conclusão não pode anteceder a data de plantação ou a última colheita registada, nem ser posterior à data atual. A conclusão é reversível.|
| RN10 | Ao registar uma colheita ou alterar o seu peso, este deve ser superior a 0 kg e inferior ou igual a 100 kg. |
| RN11 | Uma colheita deve estar associada a uma plantação. A data da colheita deve estar compreendida entre a data de plantação e a data atual, não podendo ser posterior à data de conclusão da plantação, quando existente. Estas restrições devem ser respeitadas também durante a edição dos registos.|
| RN12 | Quando não existirem dados suficientes para apresentar uma estimativa de desenvolvimento, esta deve ser apresentada como indisponível. |
| RN13 | Uma plantação não pode estar simultaneamente terminada com sucesso e terminada sem sucesso. |
| RN14 | Uma plantação não terminada cuja data de plantação seja futura é considerada planeada. |
| RN15 | Apenas podem ser registadas novas colheitas em plantações ativas. |
| RN16 | O nome de uma horta deve ser único por proprietário, não pode estar vazio e deve possuir um máximo de 255 caracteres. |
| RN17 | A eliminação de uma horta implica a eliminação de todas as plantações e respetivas colheitas. |
| RN18 | Os pesos desconhecidos não devem ser considerados iguais a zero no cálculo das estatísticas de produção. Quando existirem colheitas sem peso associado, a produção calculada deve ser identificada como parcial ou indisponível, consoante os dados existentes. |



**Observação:**

Os registos anteriormente existentes na Growstuff que não respeitem os limites de quantidade ou peso definidos pela aplicação permanecem disponíveis para consulta.


### 2.5. Modelo de domínio

O modelo de domínio representa os principais conceitos do problema, os seus atributos e as respetivas associações.

![Modelo de domínio](../diagramas/svg/DM.svg)

#### 2.5.1. Tipos enumerados

Os tipos enumerados representam conjuntos finitos de valores admissíveis para determinados atributos do modelo de domínio.

Para simplificar a representação gráfica do modelo, os valores possíveis de cada tipo enumerado encontram-se definidos na
tabela seguinte.


| Tipo enumerado | Valores possíveis |
|---|---|
| `EstadoPlantacao` | Planeada, Em cultivo, Terminada com sucesso, Terminada sem sucesso |
| `ResultadoConclusao` | Sucesso, Sem sucesso |
| `ExposicaoSolar` | Sol, Meia-sombra, Sombra |
| `OrigemPlantacao` | Semente, Muda, Estaca, Espontânea, Divisão de raiz, Estolho, Bulbo, Raiz/Tubérculo, Raiz nua, Planta desenvolvida, Enxertia, Mergulhia |

O estado da plantação é um atributo derivado, determinado a partir do resultado da conclusão e da comparação entre a data de plantação e a data atual.

As estatísticas de produção e os indicadores temporais são calculados a partir da informação existente, não sendo necessário armazenar permanentemente os seus valores.

A multiplicidade `[0..1]` representa um atributo opcional.

## 3. Casos de Uso (UC)

O diagrama seguinte apresenta os casos de uso da aplicação,
organizados de acordo com as suas áreas funcionais.

![Diagrama global de casos de uso](../diagramas/svg/UCD.svg)

### 3.1. UC01 — Registar plantação

![SSD do UC01](../diagramas/svg/UC01-SSD.svg)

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

A cultura, a horta, a data de plantação e a quantidade de plantas são informações obrigatórias. As observações, a exposição solar e a origem da plantação são opcionais.    

Em caso de falha na obtenção das culturas, o sistema informa o utilizador de que não foi possível concluir a pesquisa, permitindo uma nova tentativa.


### 3.2. UC02 — Listar plantações

![SSD do UC02](../diagramas/svg/UC02-SSD.svg)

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

**Fluxo opcional**

4. O utilizador seleciona um filtro.
5. O sistema apresenta as plantações correspondentes.

**Fluxo alternativo**

6. Falha na obtenção das plantações: o sistema informa o utilizador de que não foi possível obter os dados.

**Observações**

Os filtros disponíveis são Todas, Planeadas, Em cultivo, Terminadas com sucesso e Terminadas sem sucesso, sendo Todas o filtro predefinido.

O utilizador pode alterar o filtro repetidamente.

Quando não existirem plantações correspondentes à horta e ao filtro selecionados, o sistema apresenta uma lista vazia. Esta situação não constitui um erro.


### 3.3. UC03 — Consultar detalhes de uma plantação

![SSD do UC03](../diagramas/svg/UC03-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Consultar os detalhes e acompanhar o progresso temporal de uma plantação. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador tem acesso à lista de plantações. |
| Pós-condição | Os detalhes e o progresso temporal da plantação selecionada são apresentados ao utilizador. |

**Fluxo principal**

1. O utilizador seleciona uma plantação.
2. O sistema obtém os detalhes da plantação através da API da Growstuff.
3. O sistema apresenta os detalhes e o progresso temporal da plantação.

**Fluxo opcional**

4. O utilizador solicita informação adicional sobre a cultura.
5. O sistema obtém a informação da cultura através da API da Growstuff, caso ainda não disponha dessa informação.
6. O sistema apresenta a informação adicional e a comparação entre as estimativas de desenvolvimento e os acontecimentos reais registados.

**Fluxos alternativos**

7. Falha na obtenção da informação adicional: o sistema informa o utilizador de que não foi possível obter essa informação, mantendo os detalhes anteriormente apresentados.

8. Falha na obtenção dos detalhes da plantação: o sistema informa o utilizador de que não foi possível obter os dados.

**Observações**

A informação adicional sobre a cultura apenas é carregada quando solicitada pelo utilizador, podendo ser reutilizada enquanto se mantiver válida.

O progresso temporal não representa uma medição do crescimento biológico das plantas.

Caso a duração estimada da plantação seja ultrapassada, o progresso temporal apresentado permanece nos 100% e o utilizador é informado do número de dias decorridos além da duração prevista.

A inexistência de dados suficientes para apresentar uma estimativa não constitui um erro. Nesse caso, a estimativa é apresentada como indisponível.

A última colheita registada não representa necessariamente a última colheita definitiva de uma plantação que ainda se encontra ativa.

O progresso temporal deve ser determinado a partir de informação adequada à duração estimada da plantação, não devendo a duração real de uma plantação terminada ser confundida com a sua duração prevista.


### 3.4. UC04 — Editar plantação

![SSD do UC04](../diagramas/svg/UC04-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Alterar os dados de uma plantação existente. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador está a consultar os detalhes de uma plantação que tem autorização para editar. |
| Pós-condição | As alterações efetuadas à plantação encontram-se registadas. |

**Fluxo principal**

1. O utilizador solicita a edição da plantação.
2. O sistema apresenta os dados atuais da plantação.
3. O utilizador altera os dados pretendidos.
4. O sistema atualiza a disponibilidade da ação de confirmação de acordo com a validade dos dados e a existência de alterações.
5. O utilizador confirma as alterações.
6. O sistema tenta atualizar os dados da plantação através da API da Growstuff.
7. O sistema informa o utilizador de que as alterações foram registadas com sucesso.

**Fluxo alternativo**

8. Falha na atualização da plantação: o sistema informa o utilizador de que não foi possível confirmar o registo das alterações.

**Observações**

O utilizador pode alterar a quantidade de plantas, a data de plantação, as observações, a exposição solar, a origem da plantação e os dados relativos à sua conclusão.

A cultura e a horta associadas à plantação não podem ser alteradas.

O utilizador pode reativar uma plantação anteriormente terminada, removendo a informação relativa à sua conclusão.

O utilizador pode alterar os dados repetidamente antes de confirmar a operação.

A confirmação apenas estará disponível quando existirem alterações e os dados respeitarem as regras de negócio.

A data de plantação não pode ser alterada para uma data posterior à primeira colheita registada.

O utilizador pode indicar a conclusão da plantação através da alteração do seu estado.

O utilizador pode abandonar a edição sem guardar as alterações.


### 3.5. UC05 — Eliminar plantação

![SSD do UC05](../diagramas/svg/UC05-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Eliminar uma plantação existente e as respetivas colheitas. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador está a consultar uma plantação que tem autorização para eliminar. |
| Pós-condição | A plantação e as respetivas colheitas encontram-se eliminadas. |

**Fluxo principal**

1. O utilizador solicita a eliminação da plantação.
2. O sistema solicita a confirmação da eliminação, informando o utilizador de que as colheitas associadas também serão eliminadas.
3. O utilizador confirma a eliminação.
4. O sistema tenta eliminar a plantação através da API da Growstuff.
5. O sistema informa o utilizador de que a plantação foi eliminada com sucesso e apresenta a lista atualizada de plantações.

**Fluxos alternativos**

6. Falha na eliminação da plantação: o sistema informa o utilizador de que não foi possível confirmar a eliminação.

7. O utilizador cancela a eliminação.

8. O sistema mantém a apresentação dos detalhes da plantação.

**Observações**

A eliminação de uma plantação é irreversível e implica a eliminação em cascata das colheitas associadas, conforme validado nos testes à REST API da Growstuff.


### 3.6. UC06 — Registar colheita

![SSD do UC06](../diagramas/svg/UC06-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Registar uma colheita associada a uma plantação existente. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador está a consultar uma plantação ativa, na qual tem autorização para registar colheitas. |
| Pós-condição | Uma nova colheita encontra-se registada e associada à plantação selecionada. |

**Fluxo principal**

1. O utilizador solicita o registo de uma colheita.
2. O sistema solicita os dados da colheita.
3. O utilizador introduz ou altera os dados.
4. O sistema atualiza a disponibilidade da ação de confirmação de acordo com a validade dos dados.
5. O utilizador confirma o registo da colheita.
6. O sistema tenta registar a colheita através da API da Growstuff.
7. O sistema informa o utilizador de que a colheita foi registada com sucesso e apresenta a informação atualizada da plantação.

**Fluxo alternativo**

8. Falha no registo da colheita: o sistema informa o utilizador de que não foi possível confirmar o registo.

**Observações**

A colheita é associada automaticamente à plantação selecionada e à respetiva cultura.

O utilizador pode introduzir o peso em gramas ou quilogramas.

O utilizador pode alterar os dados repetidamente antes de confirmar a operação ou abandonar o registo sem guardar os dados.

O registo de novas colheitas encontra-se indisponível para plantações planeadas ou terminadas. Uma plantação terminada pode ser reativada para permitir o registo de colheitas em falta.


### 3.7. UC07 — Consultar histórico e estatísticas de colheitas

![SSD do UC07](../diagramas/svg/UC07-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Consultar o histórico de colheitas de uma plantação e as respetivas estatísticas de produção. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador está a consultar os detalhes de uma plantação. |
| Pós-condição | O histórico de colheitas e as respetivas estatísticas de produção são apresentados ao utilizador. |

**Fluxo principal**

1. O utilizador solicita a consulta do histórico de colheitas.
2. O sistema obtém as colheitas associadas à plantação através da API da Growstuff.
3. O sistema apresenta o histórico, as estatísticas de produção e a representação gráfica predefinida, quando existirem dados suficientes.

**Fluxo opcional**

4. O utilizador seleciona outra representação gráfica.
5. O sistema apresenta a representação gráfica selecionada.

**Fluxo alternativo**

6. Falha na obtenção das colheitas: o sistema informa o utilizador de que não foi possível obter os dados.

**Observações**

As estatísticas incluem o número de colheitas, a produção acumulada, a produção média por colheita com peso conhecido e os valores máximo e mínimo dos pesos disponíveis.                                                 

O histórico de colheitas é apresentado por ordem cronológica decrescente.

As estatísticas de produção são calculadas a partir da totalidade das colheitas associadas à plantação, considerando os pesos disponíveis.

As representações gráficas disponíveis são o gráfico de barras da produção por colheita e o gráfico de linhas da produção acumulada. O utilizador pode alternar repetidamente entre ambas.

O utilizador pode consultar os pesos em gramas ou quilogramas.

A inexistência de colheitas não constitui um erro.

O histórico e as estatísticas de colheitas podem ser consultados independentemente do estado da plantação.


### 3.8. UC08 — Editar colheita

![SSD do UC08](../diagramas/svg/UC08-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Alterar os dados de uma colheita existente. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador está a consultar o histórico de colheitas de uma plantação e tem autorização para editar a colheita selecionada. |
| Pós-condição | As alterações efetuadas à colheita encontram-se registadas. |

**Fluxo principal**

1. O utilizador solicita a edição de uma colheita.
2. O sistema apresenta os dados atuais da colheita.
3. O utilizador altera os dados pretendidos.
4. O sistema atualiza a disponibilidade da ação de confirmação de acordo com a validade dos dados e a existência de alterações.
5. O utilizador confirma as alterações.
6. O sistema tenta atualizar os dados da colheita através da API da Growstuff.
7. O sistema informa o utilizador de que as alterações foram registadas com sucesso e apresenta a informação atualizada.

**Fluxo alternativo**

8. Falha na atualização da colheita: o sistema informa o utilizador de que não foi possível confirmar o registo das alterações.

**Observações**

O utilizador pode alterar os dados repetidamente antes de confirmar a operação.

A confirmação apenas estará disponível quando existirem alterações e os dados respeitarem as regras de negócio.

A plantação e a cultura associadas à colheita não podem ser alteradas.

A edição de colheitas é permitida independentemente do estado da plantação, desde que sejam respeitadas as restrições relativas às datas e ao peso.

O utilizador pode abandonar a edição sem guardar as alterações.


### 3.9. UC09 — Eliminar colheita

![SSD do UC09](../diagramas/svg/UC09-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Eliminar uma colheita associada a uma plantação existente. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador está a consultar o histórico de colheitas de uma plantação e tem autorização para eliminar a colheita selecionada. |
| Pós-condição | A colheita selecionada encontra-se eliminada, mantendo-se a respetiva plantação. |

**Fluxo principal**

1. O utilizador solicita a eliminação de uma colheita.
2. O sistema solicita a confirmação da eliminação.
3. O utilizador confirma a eliminação.
4. O sistema tenta eliminar a colheita através da API da Growstuff.
5. O sistema informa o utilizador de que a colheita foi eliminada com sucesso e apresenta a informação atualizada.

**Fluxos alternativos**

6. Falha na eliminação da colheita: o sistema informa o utilizador de que não foi possível confirmar a eliminação.

7. O utilizador cancela a eliminação.
8. O sistema mantém a apresentação do histórico de colheitas.

**Observações**

A eliminação de uma colheita é irreversível e não implica a eliminação da plantação associada.

A eliminação de colheitas é permitida independentemente do estado da plantação.

Caso sejam eliminadas todas as colheitas de uma plantação, o sistema apresenta um histórico vazio.


### 3.10. UC10 — Configurar credenciais de acesso

![SSD do UC10](../diagramas/svg/UC10-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Configurar, alterar ou remover as credenciais de acesso à Growstuff. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador possui uma conta na Growstuff. |
| Pós-condição | A configuração de acesso encontra-se guardada ou atualizada no dispositivo. |

**Fluxo principal**

1. O utilizador acede à configuração das credenciais.
2. O sistema apresenta o formulário de configuração.
3. O utilizador introduz ou altera os dados.
4. O sistema atualiza a disponibilidade da ação de confirmação.
5. O utilizador confirma a configuração.
6. O sistema tenta identificar o membro através da API da Growstuff.
7. O sistema guarda a configuração de forma segura e persistente.
8. O sistema informa o utilizador de que a configuração foi guardada com sucesso.

**Fluxos alternativos**

9. Falha no armazenamento: o sistema informa o utilizador de que não foi possível guardar a configuração.
10. Membro inexistente: o sistema informa o utilizador de que o nome de utilizador não foi encontrado.
11. Falha na consulta: o sistema informa o utilizador de que não foi possível obter os dados do membro.

**Fluxo secundário — Remover API Token**

12. O utilizador solicita a remoção do API Token.
13. O sistema tenta remover o token guardado no dispositivo.
14. O sistema informa o utilizador de que o token foi removido.
15. Em caso de falha, o sistema informa o utilizador de que não foi possível remover o token.

**Observações**

A criação de contas e a geração de API Tokens são efetuadas exclusivamente através do website da Growstuff.

A configuração é recuperada automaticamente nas utilizações seguintes da aplicação.

A configuração é constituída pelo nome de utilizador, pelo identificador do membro obtido através da API e pelo API Token introduzido pelo utilizador.  

A identificação do membro através do nome de utilizador não permite confirmar a validade ou a titularidade do API Token. Os erros de autenticação e autorização são tratados durante as operações que exigem credenciais.

A remoção do token não implica a eliminação da conta nem a revogação do token na Growstuff e mantém a identificação do membro configurado, permitindo continuar a consultar os seus dados públicos.

As operações de consulta de informação pública permanecem disponíveis na ausência de um token válido.

Uma falha na alteração das credenciais não deverá eliminar a configuração anteriormente guardada.


### 3.11. UC11 — Consultar e selecionar horta

![SSD do UC11](../diagramas/svg/UC11-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Consultar as hortas associadas à conta configurada e selecionar a horta que se pretende gerir. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | Existe uma conta Growstuff configurada na aplicação. |
| Pós-condição | A horta selecionada encontra-se disponível para gestão na aplicação. |

**Fluxo principal**

1. O utilizador solicita a consulta das hortas.
2. O sistema obtém as hortas associadas ao membro através da API da Growstuff.
3. O sistema apresenta a lista de hortas.
4. O utilizador seleciona uma horta.
5. O sistema apresenta a lista de plantações da horta selecionada (UC02).

**Fluxos alternativos**

6. Nenhuma horta disponível: o sistema informa o utilizador de que não existem hortas associadas à conta configurada.
7. Falha na consulta: o sistema informa o utilizador de que não foi possível obter as hortas.

**Observações**

O utilizador pode regressar à lista de hortas e selecionar outra horta a qualquer momento.

A inexistência de hortas não constitui um erro.

A consulta e seleção de hortas não exigem um API Token válido, uma vez que correspondem a operações de consulta de informação pública.


### 3.12. UC12 — Consultar síntese da atividade da horta

![SSD do UC12](../diagramas/svg/UC12-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Consultar uma síntese da atividade e das estatísticas de produção de uma horta. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador selecionou uma horta. |
| Pós-condição | A informação disponível sobre a atividade e a produção da horta é apresentada ao utilizador. |

**Fluxo principal**

1. O utilizador solicita a consulta da síntese da horta.
2. O sistema obtém as plantações associadas à horta através da API da Growstuff, caso não disponha da totalidade da informação atualizada.
3. Caso existam plantações, o sistema obtém as respetivas colheitas através da API da Growstuff, caso não disponha da totalidade da informação atualizada.
4. O sistema calcula os indicadores de atividade e as estatísticas de produção.
5. O sistema apresenta a síntese da horta.

**Fluxo alternativo — Falha na obtenção das colheitas**

6. O sistema apresenta a informação relativa às plantações e informa o utilizador de que não foi possível obter as estatísticas de produção.

**Fluxo opcional — Consulta de informação adicional**

7. O utilizador seleciona um indicador ou solicita informação adicional.
8. O sistema apresenta a informação solicitada, quando disponível, ou encaminha o utilizador para a lista de plantações com o filtro correspondente.

**Fluxo alternativo — Falha na obtenção das plantações**

9. O sistema informa o utilizador de que não foi possível obter os dados necessários.

**Observações**

A consulta da síntese é opcional. A lista de plantações constitui o ecrã principal da horta.

A síntese inclui o número total de plantações, a sua distribuição por estado, o número de plantas em cultivo, o número de colheitas e a produção acumulada da horta.

O utilizador pode expandir a visão geral para consultar a distribuição das plantações e das plantas em cultivo por cultura, ordenada por número de plantações, de forma decrescente.

Os indicadores relativos aos estados das plantações permitem aceder à lista de plantações com o filtro correspondente (UC02).

O indicador de produção acumulada permite consultar as representações gráficas da produção por cultura e da sua evolução temporal acumulada.

O indicador do número de colheitas permite consultar o histórico global de colheitas da horta, por ordem cronológica decrescente.

As estatísticas são calculadas pela aplicação a partir da totalidade dos registos relevantes.

O sistema deverá minimizar o número de pedidos à API, reutilizando informação atualizada e recorrendo à consulta conjunta de colheitas.

A inexistência de plantações ou colheitas não constitui um erro.


### 3.13. UC13 — Registar horta

![SSD do UC13](../diagramas/svg/UC13-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Registar uma nova horta na Growstuff. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | Existe uma conta Growstuff configurada na aplicação e o utilizador dispõe das credenciais necessárias. |
| Pós-condição | Uma nova horta encontra-se registada e disponível para seleção. |

**Fluxo principal**

1. O utilizador solicita o registo de uma horta.
2. O sistema solicita o nome da horta.
3. O utilizador introduz ou altera o nome.
4. O sistema atualiza a disponibilidade da ação de confirmação de acordo com a validade do nome.
5. O utilizador confirma o registo.
6. O sistema tenta registar a horta através da API da Growstuff.
7. O sistema informa o utilizador de que a horta foi registada com sucesso e apresenta a lista atualizada de hortas.

**Fluxo alternativo**

8. Falha no registo da horta: o sistema informa o utilizador de que não foi possível confirmar o registo.

**Observações**

O nome da horta é o único dado introduzido pelo utilizador.

O utilizador pode alterar o nome repetidamente antes de confirmar a operação ou abandonar o registo sem guardar o nome.

A nova horta é associada ao titular do API Token utilizado no pedido. Caso o proprietário da horta devolvido pela API não corresponda ao membro configurado na aplicação, o sistema informa o utilizador da divergência entre as credenciais.

### 3.14. UC14 — Editar horta

![SSD do UC14](../diagramas/svg/UC14-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Alterar o nome de uma horta existente. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador tem acesso à horta e dispõe das credenciais necessárias para a editar. |
| Pós-condição | O nome da horta encontra-se atualizado. |

**Fluxo principal**

1. O utilizador solicita a edição de uma horta.
2. O sistema apresenta o nome atual da horta.
3. O utilizador altera o nome.
4. O sistema atualiza a disponibilidade da ação de confirmação de acordo com a validade do nome e a existência de alterações.
5. O utilizador confirma as alterações.
6. O sistema tenta atualizar o nome da horta através da API da Growstuff.
7. O sistema informa o utilizador de que a alteração foi registada com sucesso e apresenta a informação atualizada.

**Fluxo alternativo**

8. Falha na atualização da horta: o sistema informa o utilizador de que não foi possível confirmar o registo da alteração.

**Observações**

O nome da horta é o único atributo editável.

O utilizador pode alterar o nome repetidamente antes de confirmar a operação.

A confirmação apenas estará disponível quando existir uma alteração e o nome respeitar as regras de negócio.

A alteração do nome da horta não afeta as plantações e colheitas associadas.

O utilizador pode abandonar a edição sem guardar as alteração.


### 3.15. UC15 — Eliminar horta

![SSD do UC15](../diagramas/svg/UC15-SSD.svg)

| Campo | Especificação |
|---|---|
| Descrição | Eliminar uma horta existente e as respetivas plantações e colheitas. |
| Ator principal | Utilizador |
| Ator secundário | Growstuff REST API |
| Pré-condição | O utilizador tem acesso à horta e dispõe das credenciais necessárias para a eliminar. |
| Pós-condição | A horta, as plantações e as respetivas colheitas encontram-se eliminadas. |

**Fluxo principal**

1. O utilizador solicita a eliminação de uma horta.
2. O sistema solicita a confirmação da eliminação, informando o utilizador de que todas as plantações e respetivas colheitas também serão eliminadas.
3. O utilizador confirma a eliminação.
4. O sistema tenta eliminar a horta através da API da Growstuff.
5. O sistema informa o utilizador de que a horta foi eliminada com sucesso e apresenta a lista atualizada de hortas.

**Fluxos alternativos**

6. Falha na eliminação da horta: o sistema informa o utilizador de que não foi possível confirmar a eliminação.

7. O utilizador cancela a eliminação.
8. O sistema mantém a apresentação da informação anterior.

**Observações**

A eliminação de uma horta é irreversível e implica a eliminação em cascata de todas as plantações e respetivas colheitas, conforme validado nos testes à REST API da Growstuff.

Após a eliminação bem-sucedida, o sistema deverá atualizar a informação disponível na aplicação, removendo os dados associados à horta eliminada.

A eliminação de uma horta não implica a eliminação das credenciais de acesso nem das restantes hortas.

Caso seja eliminada a última horta do membro, o sistema apresenta uma lista vazia.


### 3.16. Matriz de rastreabilidade

A matriz de rastreabilidade estabelece a correspondência entre os requisitos funcionais e os casos de uso da aplicação, permitindo verificar a cobertura das funcionalidades identificadas durante a análise.

| Requisito | Funcionalidade | Casos de uso |
|---|---|---|
| RF01 | Pesquisa e seleção de culturas | UC01 |
| RF02 | Consulta e seleção de hortas | UC11 |
| RF03 | Registo de plantações | UC01 |
| RF04 | Consulta de plantações e respetivos detalhes | UC02, UC03 |
| RF05 | Edição de plantações | UC04 |
| RF06 | Eliminação de plantações | UC05 |
| RF07 | Consulta de informação sobre culturas | UC03 |
| RF08 | Registo de colheitas | UC06 |
| RF09 | Consulta do histórico de colheitas | UC07, UC12 |
| RF10 | Consulta de estimativas temporais | UC03 |
| RF11 | Configuração e gestão das credenciais de acesso | UC10 |
| RF12 | Filtragem das plantações por estado | UC02, UC12 |
| RF13 | Consulta do progresso temporal das plantações | UC03 |
| RF14 | Comparação entre estimativas e acontecimentos reais | UC03 |
| RF15 | Consulta de estatísticas de produção | UC07, UC12 |
| RF16 | Representação gráfica da produção | UC07, UC12 |
| RF17 | Edição de colheitas | UC08 |
| RF18 | Eliminação de colheitas | UC09 |
| RF19 | Conclusão e reativação de plantações | UC04 |
| RF20 | Consulta da síntese da atividade da horta | UC12 |
| RF21 | Registo de hortas | UC13 |
| RF22 | Edição do nome de hortas | UC14 |
| RF23 | Eliminação de hortas | UC15 |

Todos os requisitos funcionais identificados encontram-se associados a pelo menos um caso de uso, garantindo a sua cobertura ao nível da análise.


## 4. Validação técnica da REST API

Testes manuais realizados através do Windows PowerShell 5.1, utilizando um API Token e uma horta de teste.

| Operação | Resultado observado |
|---|---|
| GET `/api/v1/crops/search?term=tomato` | Catálogo consultado com sucesso. |
| GET — Paginação da pesquisa de culturas | Identificada uma inconsistência na ligação `links.next`, que remete para o catálogo geral em vez do endpoint de pesquisa. |
| GET — Paginação manual da pesquisa de culturas | Validada a obtenção da segunda página através da construção explícita do endereço do pedido, contornando a inconsistência identificada em `links.next`. |
| GET — Consulta pública com token inválido | A API devolveu HTTP 200, confirmando que a consulta pública testada não permite validar o API Token. |
| GET — Consulta de membro | Validada a obtenção dos dados públicos de um membro através do seu identificador. |
| GET — Pesquisa por username | Validada a obtenção do identificador do membro através do nome de utilizador. |
| GET — Hortas por proprietário | Validada a consulta das hortas associadas a um determinado membro. |
| GET — Consulta individual de horta | Validada a consulta de uma horta existente através do seu identificador. |
| GET — Plantações por horta | Validada a consulta de plantações através do filtro `garden_id`. |
| GET `/api/v1/plantings/{id}` | Plantação consultada após criação. |
| GET `/api/v1/harvests?filter[planting_id]={id}` | Colheitas de uma plantação consultadas com sucesso. |
| GET — Consulta conjunta de colheitas | Validada a consulta simultânea das colheitas de duas plantações, utilizando identificadores separados por vírgulas no filtro `planting_id`. |
| GET — Colheitas por proprietário | Validada a consulta das colheitas associadas a um determinado membro, tendo sido obtidos os mesmos registos e o mesmo peso acumulado que na consulta conjunta de plantações. |
| POST `/api/v1/gardens` | Horta de teste criada com sucesso; autenticação de escrita validada. |
| POST `/api/v1/plantings` | Plantação de cinco tomateiros Cherry criada com sucesso. |
| POST `/api/v1/harvests` | Duas colheitas associadas a uma plantação registadas com sucesso. |
| PATCH — Editar horta | Validada a alteração do nome de uma horta. |
| PATCH `/api/v1/plantings/{id}` | Quantidade alterada de cinco para sete plantas. |
| PATCH — Data de plantação futura | A API permite registar uma data de plantação futura e apresenta um progresso de 0%. |
| PATCH — Conclusão da plantação | Validadas a conclusão com sucesso e a conclusão sem sucesso. |
| PATCH — Reativação | Validada a reativação de uma plantação terminada. |
| PATCH — Estados incompatíveis | A atribuição simultânea de `true` a `finished` e `failed` foi rejeitada com HTTP 422. |
| PATCH — Data de conclusão isolada | A API aceita uma data de conclusão mesmo quando os atributos `finished` e `failed` são falsos. |
| PATCH `/api/v1/harvests/{id}` | Peso e data de uma colheita alterados com sucesso. |
| DELETE — Eliminar horta | A API devolveu HTTP 204 após a eliminação da horta. |
| DELETE — Eliminação em cascata da horta | Confirmada a eliminação da horta, da plantação e da colheita associadas através de pedidos GET posteriores, que devolveram HTTP 404. |
| DELETE `/api/v1/plantings/{id}` | Eliminação validada através dos códigos HTTP 204 e 404 em pedidos de teste. |
| DELETE `/api/v1/harvests/{id}` | Eliminação individual observada através da atualização dos dados da plantação. |
| POST e PATCH — Campos opcionais | Validadas a atribuição, alteração e remoção dos valores de `sunniness` e `planted-from`, utilizando as opções testadas. |
| Normalização do peso | O atributo `si-weight` devolve o peso em quilogramas sob a forma de um valor numérico. |
| Produção acumulada | Soma dos pesos das colheitas validada através do PowerShell. |
| Atualização das datas de colheita | Atualização automática das datas da primeira e última colheitas após registo, edição e eliminação. |
| Eliminação em cascata | A eliminação de uma plantação eliminou automaticamente as duas colheitas associadas. |


Os testes realizados demonstraram o suporte das operações CRUD sobre os recursos `Garden`, `Planting` e `Harvest`.

Foi validada a eliminação em cascata de hortas, plantações e respetivas colheitas, bem como a atualização automática das datas da primeira e última colheitas após alterações aos registos de colheitas.

As respostas aos pedidos GET e PATCH apresentaram relações com ligações para os recursos associados, enquanto as respostas aos pedidos POST incluíram também identificadores em objetos `data` e, em determinados casos, recursos associados no array `included`. Estas diferenças deverão ser consideradas na implementação.


### 4.1. Limitações técnicas identificadas

Durante a validação da REST API da Growstuff foram identificados os seguintes comportamentos relevantes:

- A consulta de informação pública não permite confirmar a validade ou a titularidade do API Token.
- As ligações de paginação devolvidas pelo endpoint de pesquisa de culturas podem remeter incorretamente para o catálogo geral. Esta situação pode ser contornada através da construção explícita dos endereços dos pedidos.
- Os atributos `expected-lifespan` e `percentage-grown` podem apresentar comportamentos distintos consoante o estado da plantação.
- A existência de uma data de conclusão não implica necessariamente que uma plantação esteja identificada pela API como terminada.
- A consulta conjunta de colheitas foi validada com duas plantações. A paginação dos resultados e a exclusão de registos de outras plantações serão verificadas durante a implementação.

Estes comportamentos deverão ser considerados durante o design e a implementação da aplicação.


## 5. Próximos passos

- Analisar os exemplos de implementação disponibilizados no Moodle.
- Definir a arquitetura da aplicação segundo o padrão Flux.
- Definir o modelo de dados da aplicação e o seu mapeamento com os recursos da REST API da Growstuff.
- Elaborar os diagramas de sequência representativos das principais operações.
- Definir a estrutura de navegação e os componentes da interface gráfica.
- Implementar e testar incrementalmente as funcionalidades.

**Referências:** enunciado `ProjectReact.pdf`; exemplo de análise e design `TP_SchoolDoc.pdf`; documentação Swagger da Growstuff: https://www.growstuff.org/api-docs/index.html.
