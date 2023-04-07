# Search API : GET
## Métodos disponíveis
 <table class="c11">
         <tr class="c30">
            <td class="c20" colspan="4" rowspan="1">
               <p class="c4"><span class="c6">Search API</span></p>
            </td>
         </tr>
         <tr class="c5">
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">Nome</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">Identifica&ccedil;&atilde;o</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">Tipo</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">Descri&ccedil;&atilde;o</span></p>
            </td>
         </tr>
         <tr class="c5">
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">Search</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">/search.json</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">String</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c13">Retorna um resultado correspondente com a busca, seja autor ou obra.</span></p>
            </td>
         </tr>
     </table>

 ### Parâmetros de Query
        
<table>
         <tr class="c5">
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">q</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">/search.json?q=mulheres+empilhadas</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">String</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">&nbsp;Retorna atributos que estejam relacionados a query especificada</span></p>
            </td>
         </tr>
         <tr class="c5">
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">sort</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">/search.json?sort={tipo}</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">String</span></p>
            </td>
            <td class="c18" colspan="1" rowspan="1">
               <p class="c4"><span class="c6">&nbsp;Define a forma em que ser&atilde;o ordenadas as respostas enviadas pela API</span></p>
            </td>
         </tr>
      </table>


<p class="c4 c2"><span class="c6">Os tipo para o par&acirc;metro sort est&atilde;o no link abaixo:</span></p>
      <p class="c4 c2"><span class="c16 c13 c35"><a class="c26" href="https://www.google.com/url?q=https://github.com/internetarchive/openlibrary/blob/abd73aa37ea27b4e7d70f521bfd1e30b7dc1dc6e/openlibrary/plugins/worksearch/schemes/works.py%23L113-L132&amp;sa=D&amp;source=editors&amp;ust=1680814400079761&amp;usg=AOvVaw1H362Dpgoagyo-L_yvBFr2">https://github.com/internetarchive/openlibrary/blob/abd73aa37ea27b4e7d70f521bfd1e30b7dc1dc6e/openlibrary/plugins/worksearch/schemes/works.py#L113-L132</a></span></p>
      <p class="c4 c2 c10"><span class="c6"></span></p>
      <p class="c4 c2"><span class="c6">Os par&acirc;metros retornados s&atilde;o os objetos das API Books, Author e Subject que, em seus atributos, correspondem ao termo realizado na pesquisa.</span></p>

Links de acesso as páginas:
### <a href="https://github.com/LucasRabaquim/Sovril_api/wiki/M%C3%A9todos-Books-API">API Books </a>
### <a href="https://github.com/LucasRabaquim/Sovril_api/wiki/M%C3%A9todos-Authors-API">API Author </a>
### <a href="https://github.com/LucasRabaquim/Sovril_api/wiki/M%C3%A9todos-Subject-API">API Subject </a>