# DSSMV — ProjectReact | Gestão de hortas domésticas

## 1. Contexto, problema e solução

### 1.1. Problema

A gestão de uma horta doméstica envolve diferentes culturas, quantidades de plantas, datas de plantação, condições de cultivo e colheitas. Sem uma ferramenta centralizada, torna-se difícil organizar e consultar estas informações, especialmente quando existem vários espaços de cultivo, como vasos na cozinha, na varanda ou no jardim.

### 1.2. Solução proposta

Desenvolver uma aplicação móvel que permita ao utilizador organizar as suas hortas e gerir plantações associadas a culturas existentes no catálogo da Growstuff. A aplicação permitirá criar, consultar, editar e eliminar plantações, consultar informações e estimativas de desenvolvimento das culturas e, após validação da API, registar e consultar colheitas.

A aplicação será desenvolvida em JavaScript com React Native, seguindo o padrão arquitetural Flux. A comunicação com o backend externo será realizada através da REST API da Growstuff, utilizando HTTPS e JSON:API. A implementação do padrão arquitetural Flux será realizada através da Context API do React, recorrendo aos hooks useContext e useReducer, seguindo a abordagem apresentada no exemplo HooksToDos, disponibilizado na TP13.

### 1.3. Âmbito

**V1 — Projeto base:** consulta e seleção de hortas existentes; pesquisa e seleção de culturas; CRUD de plantação; quantidade, data de plantação, observações, exposição solar e origem da plantação (os três últimos campos são opcionais); consulta de estimativas temporais; registo e consulta de colheitas sujeitos a validação técnica.

**V2 — Extensões (se houver tempo):** integração de uma segunda REST API, através do serviço RestDB, para permitir a persistência de informação complementar, nomeadamente nomes personalizados de plantações, registos de regas, medições de altura, gestão individual de plantas e históricos de desenvolvimento. A integração encontra-se sujeita a validação técnica.

V3 — Desenvolvimento futuro: tradução do catálogo de culturas e pesquisa em português, representação gráfica da disposição física da horta, gestão de vasos e canteiros e recomendações personalizadas de cultivo.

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

A introdução e submissão de dados inválidos não será possível porque a interface gráfica irá prevenir isso a partir de restrições. Apesar disto, os dados terão de ser validados antes de os enviar à API.

**Diagramas:** `UC01-CreatePlanting.puml` e `SSD-UC01-CreatePlanting.puml`.


### 2.7. UC02 — Listar plantações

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

**Fluxo secundário**

6. Falha na receção: o sistema mostra uma mensagem de erro.
Nenhuma plantação disponívelO sistema mostra uma lista vazia.

**Observações**

Em caso de nenhuma plantação estiver disponível, o sistema apresenta uma lista vazia, que não constitui um erro.


### 2.8. UC03 — Consultar detalhes de uma plantação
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
| POST `/api/v1/plantings` | Plantação de cinco tomateiros Cherry criado com sucesso. |
| GET `/api/v1/plantings/{id}` | PLantação consultada após criação. |
| PATCH `/api/v1/plantings/{id}` | Quantidade alterada de cinco para sete. |
| DELETE `/api/v1/plantings/{id}` | Eliminação confirmada por GET posterior que devolveu HTTP 404. |
| Colheitas | Operações ainda por testar. |

As quatro operações CRUD foram validadas sobre `Planting`. O código HTTP do DELETE não foi observado diretamente. A resposta GET/PATCH apresentou relações com links, enquanto a resposta POST incluiu também identificadores em objetos `data`; esta diferença deverá ser considerada na implementação.

## 4. Próximos passos

Falta consolidar os restantes casos de uso e SSDs, finalizar o modelo de domínio e definir o design de Flux a partir dos exemplos disponíveis a partir do Moodle, bem como validar a gestão de colheitas.

**Referências:** enunciado `ProjectReact.pdf`; exemplo de análise e design `TP_SchoolDoc.pdf`; documentação Swagger da Growstuff: https://www.growstuff.org/api-docs/index.html.
