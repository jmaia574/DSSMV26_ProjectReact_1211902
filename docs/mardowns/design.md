### Mapeamento de dados — Plantação

| Informação | Atributo da Growstuff | Tipo de dados | Obrigatoriedade na aplicação |
|---|---|---|---|
| Identificador | `data.id` | String | Gerado pela API |
| Cultura | `relationships.crop` | Relação | Obrigatório |
| Horta | `relationships.garden` | Relação | Obrigatório |
| Data de plantação | `planted-at` | String (data) | Obrigatório |
| Quantidade | `quantity` | Number | Obrigatório |
| Observações | `description` | String | Opcional |
| Exposição solar | `sunniness` | String | Opcional |
| Origem da plantação | `planted-from` | String | Opcional |
| Terminada com sucesso | `finished` | Boolean | Predefinido: false |
| Terminada sem sucesso | `failed` | Boolean | Predefinido: false |
| Data de conclusão | `finished-at` | String (data) | Obrigatório na conclusão |
| Duração esperada | `expected-lifespan` | Number | Fornecido pela API |
| Conclusão prevista | `finish-predicted-at` | String (data) | Fornecido pela API |
| Primeira colheita | `first-harvest-date` | String (data) | Fornecido pela API |
| Última colheita | `last-harvest-date` | String (data) | Fornecido pela API |
| Progresso | `percentage-grown` | Number | Fornecido pela API |