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
