# Subject API : GET
### Métodos disponíveis
     
| Nome        | Identificação             | Tipo    | Descrição                                                                                     |
| ----------- | ------------------------- | ------- | --------------------------------------------------------------------------------------------- |
| Subject     | /subjects/{subject}.json   | String  | Retorna dados sobre livros que tenham o assunto especificado.                                |
| details     | {identificação}?details=true | Boolean | Determina se serão retornados dados específicos sobre o assunto especificado.                |
| ebooks      | {identificação}?ebooks=true  | Boolean | Determina se deverão ser retornados somente assuntos que possuam ebooks.                      |
| published_in| {identificação}?published_in={year} | Int | Retorna todos os assuntos criados em um determinado ano. O ano deve ser informado no parâmetro year. |

### Dados retornados
<table class="c11">
         <tr class="c5">
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">Nome</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">Tipo</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">Descri&ccedil;&atilde;o</span></p>
            </td>
         </tr>
         <tr class="c5">
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">subjec_type</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">String</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">&nbsp;Tipo do assunto (gen&eacute;rico)</span></p>
            </td>
         </tr>
         <tr class="c5">
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c19 c13">name</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">String</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">&nbsp;Nome do assunto</span></p>
            </td>
         </tr>
         <tr class="c5">
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">key</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">String</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">&nbsp;Id do assunto na Api (espec&iacute;fica)</span></p>
            </td>
         </tr>
         <tr class="c5">
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">work_count</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">Int</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">&nbsp;Quantidade de livros sobre determinado assunto </span></p>
            </td>
         </tr>
         <tr class="c5">
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">works</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">Array</span></p>
            </td>
            <td class="c0" colspan="1" rowspan="1">
               <p class="c1"><span class="c6">&nbsp;Array com os objetos retornados pela works/{id}.json que possuam o assunto especificado </span></p>
               <p class="c1 c10"><span class="c6"></span></p>
            </td>
         </tr>
      </table>

<p class="c4 c2"><span class="c6">Com details=true, retorna objetos dos dados da Subject, Books e Author API, al&eacute;m das editoras (nome e quantidade de livros sobre o assunto), peoples (nome, id de seu assunto espec&iacute;fico e quantos livros o citam como assunto) e outras n&atilde;o relevantes para essa aplica&ccedil;&atilde;o. </span></p>