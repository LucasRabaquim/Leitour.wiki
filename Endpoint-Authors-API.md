# Authors API : GET
### Métodos disponíveis          
| Nome             | Identificação                         | Tipo   | Descrição                                                                                                                              |
|------------------|---------------------------------------|--------|----------------------------------------------------------------------------------------------------------------------------------------|
| Id               | authors/{id}.json                     | String | Retorna dados sobre o autor especificado.                                                                                              |
| Id               | authors/{id}/works.json               | String | Retorna dados sobre os trabalhos do autor especificado.                                                                                |
| Query Parameters |                                       |        |                                                                                                                                        |
| limit            | authors/{id}/works.json?limit=100     | Int    | "Limita a quantidade de objetos relativos à requisição a retornar.                                                                     |
| "                |                                       |        |                                                                                                                                        |
| offset           | authors/{id}/works.json?offset=20     | Int    | Determina, na lista dos objetos retornados, a partir de qual objeto na posição especificada da lista será incluída na resposta da API. |
| q                | search/authors.json?q=patricia%20melo | String | Retorna os objetos que tenham como nome da autora a string especificada                                                                |
                                             |
                                                 
### Dados retornados

| Dados retornados Author API |        |                                                                                                                                                                         |
|-----------------------------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| authors/{id}.json           |        |                                                                                                                                                                         |
| Nome                        | Tipo   | Descrição                                                                                                                                                               |
| wikipedia                   | String | LInk do artigo do autor(a) na wikipedua                                                                                                                                 |
| personal_name               | String | Nome pessoal do autor(a)                                                                                                                                                |
| key                         | String | Id do autor(a) na API                                                                                                                                                   |
| name                        | String | Nome real do(a) autor(a)                                                                                                                                                |
| alternate_names             | Array  | Array guarda outros nomes usados pelo(a) autor(a)                                                                                                                       |
| type                        | String | Determina se é um livro ou um autor                                                                                                                                     |
| links                       | Array  | Array que guarda objetos possuindo o título do site do(a) autor(a) e o link (se houver um site).                                                                        |
| photos                      | Int    | Id da foto do(a) autor(a)                                                                                                                                               |
| birth_date                  | String | Data de nascimento do(a) autor(a)                                                                                                                                       |
| bio                         | String | Biografia do(a) autor(a)                                                                                                                                                |
| authors/{id}/works.json     |        |                                                                                                                                                                         |
| Links                       | Array  | Array que possui os identificadores para acessar dados do(a) autor(a)                                                                                                   |
| entries                     | Array  | Array que contém as informações de todos os livros do autor ou autora. As entries possuem os objetos semelhantes aos retornados por works/{id}.json e isbn/{isbn}.json. |
