![Diagrama de Casos de Uso](https://github.com/JuanLiraEst/Flash/blob/main/imagens/Modelo%20de%20Caso%20de%20Uso_novo.png)

# CSU001 - Cadastra Equipamentos
<table>

<tr>
 <th>Ator(es)</th>
 <td>Fotógrafo (Prestador de Serviços)</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Cadastrar os equipamentos utilizados pelo fotógrafo durante as sessões</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>O ator deve estar registrado como fotógrafo pela empresa Flash</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>O ator terá as informações sobre seus equipamentos armazenadas pela empresa Flash</td>
</tr>

<tr>
 <th>Ponto de Inclusão</th>
 <td>N/A</td>
</tr>

<tr>
 <th>Ponto de Extensão</th>
 <td>N/A</td>
</tr>

</table>

# CSU002 - Agendar sessão
<table>

<tr>
 <th>Ator(es)</th>
 <td>Cliente</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Agendar/Marcar uma sessão de fotos com um fotógrafo</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>N/A</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>O ator terá uma sessão de fotos marcada com um fotógrafo</td>
</tr>

<tr>
 <th>Ponto de Inclusão</th>
 <td>N/A</td>
</tr>

<tr>
 <th>Ponto de Extensão</th>
 <td>N/A</td>
</tr>

</table>

# CSU003 - Avaliar sessão
<table>

<tr>
 <th>Ator(es)</th>
 <td>Fotógrafo (Prestador de serviço)</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Avaliar se a sessão poderá ser realizada por ele, dada uma especificação da sessão pelo usuário</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>Haver um interesse do usuário nos trabalhos do fotógrafo</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>O sistema recebe uma resposta do fotógrafo sobre a possibilidade de ocorrer a sessão</td>
</tr>

<tr>
 <th>Ponto de Inclusão</th>
 <td>N/A</td>
</tr>

<tr>
 <th>Ponto de Extensão</th>
 <td>N/A</td>
</tr>

</table>

# CSU004 - Cancelar sessão
<table>

<tr>
 <th>Ator(es)</th>
 <td>Cliente e Fotógrafo (Prestador de serviço)</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Viabilizar o cancelamento de uma sessão agendada entre o cliente e o fotógrafo</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>O solicitante do cancelamento deve ter uma sessão agendada para poder cancelar</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>A sessão entre o fotógrafo e o cliente estará cancelada</td>
</tr>

<tr>
 <th>Ponto de Inclusão</th>
 <td>N/A</td>
</tr>

<tr>
 <th>Ponto de Extensão</th>
 <td>N/A</td>
</tr>

</table>

# CSU005 - Feedback
<table>

<tr>
 <th>Ator(es)</th>
 <td>Cliente e Fotógrafo (Prestador de serviço)</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Realizar uma avaliação do avaliador para o avaliado. Este feedback ocorre uma vez para cada sessão</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>Deve haver uma sessão finalizada entre o avaliador e o avaliado</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>O sistema guarda a avaliação do avaliador para gerar uma nota geral, somada também com outras notas, para o avaliado</td>
</tr>

<tr>
 <th>Ponto de Inclusão</th>
 <td>N/A</td>
</tr>

<tr>
 <th>Ponto de Extensão</th>
 <td>N/A</td>
</tr>

</table>