# Authors API : GET
### Métodos disponíveis          

| Nome | Identificação | Tipo | Descrição |
|----------|----------------|---------|------------------------------------------------------------|
| Id | authors/{id}.json | String | Retorna dados sobre o autor especificado. |
| Id | authors/{id}/works.json | String | Retorna dados sobre os trabalhos do autor especificado. |                                                       

### Dados retornados
| Nome        | Tipo   | Descrição                                           |
| ----------- | ------ | --------------------------------------------------- |
| title       | String | Título do livro                                     |
| key         | String | Id do livro na API                                   |
| authors     | Array  | Array guarda o id dos autores do livro              |
| type        | String | Determina se é um livro ou um autor                 |
| description | String | Descrição do livro (sinopse)                         |
| cover       | Int    | Id da capa de livros                                 |
| subjects    | Array  | Array guarda os tópicos do livro                     |
| publishers  | Array  | Array guarda o nome das editoras associadas ao livro |

*Query Parameters*           

| Nome | Identificação | Tipo | Descrição |
|----------|----------------|---------|------------------------------------------------------------|
| limit | authors/{id}/works.json?limit=100 | Int | Limita a quantidade de objetos relativos à requisição a retornar. No exemplo: o limite é de 100 livros do autor. |
| offset | authors/{id}/works.json?offset=20 | Int | Determina, na lista dos objetos retornados, a partir de qual objeto na posição especificada da lista será incluída na resposta da API. |