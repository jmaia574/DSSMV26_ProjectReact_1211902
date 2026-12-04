# DSSMV — ProjectReact | Gestão de hortas domésticas

## 1. Contexto, problema e solução

### 1.1. Problema

A gestão de uma horta doméstica envolve diferentes culturas, quantidades de plantas, datas de plantação, condições de cultivo e colheitas. Sem uma ferramenta centralizada, torna-se difícil organizar e consultar estas informações, especialmente quando existem vários espaços de cultivo, como vasos na cozinha, na varanda ou no jardim.

### 1.2. Solução proposta

Desenvolver uma aplicação móvel que permita ao utilizador organizar as suas hortas e gerir grupos de cultivo associados a culturas existentes no catálogo da Growstuff. A aplicação permitirá criar, consultar, editar e eliminar grupos de cultivo, consultar informações e estimativas de desenvolvimento das culturas e, após validação da API, registar e consultar colheitas.

A aplicação será desenvolvida em JavaScript com React Native, seguindo o padrão arquitetural Flux. A comunicação com o backend externo será realizada através da REST API da Growstuff, utilizando HTTPS e JSON:API. A implementação do padrão arquitetural Flux será realizada através da Context API do React, recorrendo aos hooks useContext e useReducer, seguindo a abordagem apresentada no exemplo HooksToDos, disponibilizado na TP13.

### 1.3. Âmbito

**V1 — Projeto base:** consulta e seleção de hortas existentes; pesquisa e seleção de culturas; CRUD de grupos de cultivo; quantidade, data de plantação, observações, exposição solar e origem da plantação (os três últimos campos são opcionais); consulta de estimativas temporais; registo e consulta de colheitas sujeitos a validação técnica.

**V2 — Extensões (se houver tempo):** tradução dos nomes das culturas e pesquisa em português (eventual segunda REST API); armazenamento local complementar para nome personalizado, altura, última rega e gestão individual de plantas; gestão completa de hortas, conforme o tempo disponível.

## 2. Análise

### 2.1. Atores

| Ator | Descrição |
|---|---|
| Utilizador | Pessoa que pretende gerir uma horta doméstica. |
| Growstuff REST API | Sistema externo que fornece o catálogo de culturas e permite consultar e persistir os dados de cultivo. |

### 2.2. Requisitos funcionais (RF)


RF01 - O sistema deve permitir pesquisar e selecionar culturas do catálogo da Growstuff.

RF02 - O sistema deve permitir consultar e selecionar as hortas existentes do utilizador.

RF03 - O sistema deve permitir criar um grupo de cultivo numa horta selecionada. 

RF04 - O sistema deve permitir consultar os grupos de cultivo de uma horta e os seus detalhes.

RF05 - O sistema deve permitir editar os dados de um grupo de cultivo.

RF06 - O sistema deve permitir eliminar um grupo de cultivo. 

RF07 - O sistema deve permitir consultar informações sobre uma cultura.

RF08 - O sistema deve permitir registar uma colheita.

RF09 - O sistema deve permitir consultar colheitas.

RF10 - O sistema deve permitir consultar estimativas temporais de desenvolvimento disponibilizadas pela API, quando existentes.

RF11 - O sistema deve permitir configurar e atualizar o API Token necessário às operações autenticadas.

### 2.3. Requisitos não funcionais (RNF)

RNF01 - A interface deve ser simples e intuitiva, com pesquisa de culturas, seleção a partir de uma lista e um seletor de quantidade com botões de incremento/decremento e introdução manual.

RNF02 - A aplicação deve tratar dados inválidos, erros de autenticação e falhas de comunicação, sem confirmar operações cujo sucesso não tenha sido confirmado.

RNF03 - A definir; ainda não foram estabelecidas metas quantitativas. 

RNF04 - O código deve ser organizado e as funcionalidades principais devem ser testadas. 

RNF05 - A aplicação deve seguir o padrão arquitetural Flux. 

RNF06 - A aplicação deve ser desenvolvida em JavaScript com React Native e explorar as quatro operações CRUD através de uma REST API. 

RNF07 - A comunicação com a Growstuff deve respeitar HTTPS, os endpoints e a estrutura JSON:API documentados. 

RNF08 - O API Token deve ser protegido, não devendo ser incluído no código-fonte, no repositório Git ou em registos de diagnóstico. O mecanismo de armazenamento seguro será definido no design.

### 2.4. Regras de negócio (BR)

| ID | Regra |
|---|---|
| BR01 | Cada grupo de cultivo deve estar associado a uma única cultura/variedade do catálogo. É permitido criar vários grupos da mesma cultura. |
| BR02 | Cada grupo de cultivo deve pertencer a uma única horta. |
| BR03 | A quantidade de plantas de um grupo deve ser um número inteiro estritamente positivo (regra proposta para a aplicação; a restrição do servidor não foi testada). |
| BR04 | O utilizador apenas pode modificar ou eliminar recursos para os quais possui autorização. |

### 2.5. Dados de um grupo de cultivo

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

### 2.6. UC01 — Create Planting

| Campo | Especificação |
|---|---|
| ID | UC01 |
| Name | Create Planting |
| Description | Adicionar um grupo de cultivo a uma horta do utilizador. |
| Primary actor | Utilizador |
| Secondary actor | Growstuff REST API |
| Pre-condition | O utilizador tem um API Token configurado e pelo menos uma horta disponível. |
| Post-condition (sucesso) | Um novo grupo de cultivo encontra-se registado na horta selecionada. |

**Basic path**

1. O utilizador seleciona uma horta.
2. O utilizador solicita a criação de um grupo de cultivo.
3. O sistema solicita a identificação da cultura.
4. O utilizador pesquisa uma cultura.
5. O sistema apresenta uma lista das culturas correspondentes à pesquisa.
6. O utilizador seleciona a cultura pretendida (pode repetir a pesquisa antes de selecionar).
7. O sistema solicita os dados do grupo de cultivo.
8. O utilizador introduz os dados e confirma a criação.
9. O sistema valida os dados.
10. O sistema tenta registar o grupo de cultivo através da REST API.
11. O sistema informa o utilizador de que o grupo foi criado com sucesso.

**Alternative paths**

| Passo | Condição | Comportamento |
|---|---|---|
| 5.1 | Nenhuma cultura encontrada | O sistema apresenta uma lista vazia e permite refinar a pesquisa. Não se trata de um erro de validação. |
| 9.1 | Dados inválidos ou incompletos | O sistema apresenta os erros de validação e permite corrigir os dados. |
| 10.1 | Falha de comunicação ou de registo | O sistema informa o utilizador da falha, sem confirmar a criação. |
| 10.2 | Credencial inválida ou revogada | O sistema informa o utilizador do problema de autenticação, sem confirmar a criação. |

**Diagramas:** `UC01-CreatePlanting.puml` e `SSD-UC01-CreatePlanting.puml`.


### 2.7. UC02 — List Plantings

| Campo | Especificação |
|---|---|
| ID | UC02 |
| Name | List Plantings |
| Description | Mostrar a lista de grupos de cultivos pertencentes a uma horta específica. |
| Primary actor | Utilizador |
| Secondary actor | Growstuff REST API |
| Pre-condition | O utilizador tem, pelo menos, uma horta disponível. |
| Post-condition | Os grupos de cultivos são listados em correspondência com a horta e o filtro selecionados. |

**Basic path**

1. O utilizador seleciona uma horta.
2. O sistema recebe os grupos de cultivos da horta.
3. O sistema mostra a lista de grupos de cultivos.

**Aditional path - Filtering**

4. O utilizador seleciona um filtro.
5. O sistema mostra os grupos correspondentes.

**Alternative path**
| Condição | Comportamento |
|---|---|
| Falha na receção | O sistema mostra uma mensagem de erro. |
| Nenhum grupo disponível | O sistema mostra uma lista vazia. |

### 2.8. UC03 — Read Planting Details
### 2.9. UC04 — Update Planting
### 2.10. UC05 — 	Delete Planting

## 3. Validação técnica da REST API

Testes manuais realizados através do Windows PowerShell 5.1, utilizando um API Token e uma horta de teste.

| Operação | Resultado observado |
|---|---|
| GET `/api/v1/crops/search?term=tomato` | Catálogo consultado com sucesso. |
| POST `/api/v1/gardens` | Horta de teste criada com sucesso; autenticação de escrita validada. |
| POST `/api/v1/plantings` | Grupo de cinco tomateiros Cherry criado com sucesso. |
| GET `/api/v1/plantings/{id}` | Grupo consultado após criação. |
| PATCH `/api/v1/plantings/{id}` | Quantidade alterada de cinco para sete. |
| DELETE `/api/v1/plantings/{id}` | Eliminação confirmada por GET posterior que devolveu HTTP 404. |
| Colheitas | Operações ainda por testar. |

As quatro operações CRUD foram validadas sobre `Planting`. O código HTTP do DELETE não foi observado diretamente. A resposta GET/PATCH apresentou relações com links, enquanto a resposta POST incluiu também identificadores em objetos `data`; esta diferença deverá ser considerada na implementação.

## 4. Próximos passos

Falta consolidar os restantes casos de uso e SSDs, finalizar o modelo de domínio e definir o design de Flux a partir dos exemplos disponíveis a partir do Moodle, bem como validar a gestão de colheitas.

**Referências:** enunciado `ProjectReact.pdf`; exemplo de análise e design `TP_SchoolDoc.pdf`; documentação Swagger da Growstuff: https://www.growstuff.org/api-docs/index.html.
