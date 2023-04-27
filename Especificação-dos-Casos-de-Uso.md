# CSU001 - Cadastrar equipamento
### Fluxo principal
<table>
<tr>
 <th>Ator</th>
 <th>Sistema</th>
</tr>

<tr>
 <td>1. Ator preenche as informações sobre seus equipamentos no sistema</td>
 <td>2. Sistema analisa as informações inseridas e envia um email de confirmação de cadastro de equipamento para o ator<td>
</tr>

<tr>
 <td></td>
 <td>3. Sistema armazena as informações inseridas num banco de dados<td>
</tr>

<tr>
 <td></td>
 <td>4. Sistema exibe mensagem de sucesso para o ator<td>
</tr>
</table>

### Fluxo alternativo
<table>
<tr>
 <th>Ator</th>
 <th>Sistema</th>
</tr>

<tr>
 <td></td>
 <td>2.1. Sistema analisa as informações e encontra uma inconsistência nos dados inseridos<td>
</tr>

<tr>
 <td></td>
 <td>2.2. Sistema exibe uma mensagem de erro para o ator dizendo que as informações estão inconsistentes<td>
</tr>

<tr>
 <td></td>
 <td>2.3. Sistema retorna para o fluxo principal, passo 1<td>
</tr>
</table>