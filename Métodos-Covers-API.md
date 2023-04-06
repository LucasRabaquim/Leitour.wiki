# Convers API
### É um caso especial por possuir outro link de acesso definido por: https://covers.openlibrary.org/{tipo}/{identificador}/{id}-{tamanho}.jpg onde:

| Nome          | Parâmetros                              | Tipo    | Descrição                                                                                     |
|---------------|-----------------------------------------|---------|-----------------------------------------------------------------------------------------------|
| Tipo          | {a\|b}                                  | Char    | Determina se a foto a procurar é de um autor ou de um livro, respectivamente.                |
| Identificador | {isbn\|oclc\|lccn\|olid\|id}            | String  | Determina se o livro do qual se obterá a capa será pesquisado pelo seu ou id. O Autor só pode ser pesquisado pelo id.isbn, oclc, lccn, olid |
| Id            | Varia de acordo com o identificador      | Mesmo do identificador  | Define o id do livro ou autor a ser procurado.                                               |                                                                                         |
| Tamanho       | {S, M, L}                               | Char    | Define o tamanho da imagem a ser retornada.                                                |

Essa Api retorna uma imagem com a extesão JPG.