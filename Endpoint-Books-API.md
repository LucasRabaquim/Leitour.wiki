# Books API : GET

## Métodos disponíveis
| Nome             | Identificação               | Tipo    | Descrição                                                      |
|------------------|-----------------------------|---------|----------------------------------------------------------------|
| Id               | works/{id}.json             | String  | Retorna dados sobre o livro especificado.                      |
| Edition (Work)   | works/{id}/editions.json    | String  | Retorna dados sobre todas as edições do livro especificado.    |
| ISBN             | isbn/{isbn}.json            | int     | Retorna dados sobre o livro especificado, procurando-o pelo seu identificador ISBN. |
| Bookshelves      | works/{id}/bookshelves.json | String  | Retorna dados sobre quantas pessoas leram, estão lendo, ou querem ler um livro especificado. |
| Rating           | works/{id}/ratings.json     | String  | Retorna dados sobre a classificação de um livro especificado.  |

### Dados retornados
| Nome          | Tipo   | Descrição                                           |
| ------------- | ------ | --------------------------------------------------- |
| title         | String | Título do livro                                     |
| key           | String | Id do livro na API                                   |
| authors       | Array  | Array guarda o id dos autores do livro              |
| type          | String | Determina se é um livro ou um autor                  |
| description   | String | Descrição do livro (sinopse)                         |
| cover         | Int    | Id da capa de livros                                 |
| subjects      | Array  | Array guarda o id dos assuntos relacionados ao livro |

### works/{id}.json e isbn/{isbn}.json

| Nome                               | Tipo   | Descrição                                                                             |
|------------------------------------|--------|---------------------------------------------------------------------------------------|
| title                              | String | Título do livro                                                                       |
| key                                | String | Id do livro na API                                                                    |
| authors                            | Array  | Array guarda o id dos autores do livro                                                |
| type                               | String | Determina se é um livro ou um autor                                                   |
| description                        | String | Descrição do livro (sinopse)                                                          |
| cover                              | Int    | Id da capa de livros                                                                  |
| subjects                           | Array  | Array que guarda as Strings dos assuntos relacionados ao livro                        |
| works/{id}/editions.json           |        |                                                                                       |
| title                              | String | Título do livro                                                                       |
| entries                            | Array  | Array que guarda objetos com as informações de cada livro nas duas diferentes edições |
| Dados de entries                   |        |                                                                                       |
| isbn_13                            | Int    | Código do ISBN 13                                                                     |
| isbn_10                            | Int    | Código do ISBN 10                                                                     |
| languages                          | Array  | Array com os idiomas disponíveis do livro                                             |
| subjects                           | Array  | Array que guarda as Strings dos assuntos relacionados ao livro                        |
| full_title                         | String | Nome completo do livro (que pode ser igual ao title)                                  |
| works                              | Array  | Array com os Id’s dos livros que correspondem a edição                                |
| publish_date                       | String | Data de publicação do livro                                                           |
| publishers                         | Array  | Array com as editoras do livro                                                        |
| number_of_pages                    | Int    | Quantidade de páginas do livro                                                        |


