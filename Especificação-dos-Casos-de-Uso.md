# CSU001 - Cadastrar equipamento
_Feito por Pedro Henrique Barbieri_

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

### Fluxo principal
```
1. Fotógrafo acessa aba de perfil do usuário;
2. Sistema exibe informações sobre o fotógrafo;
3. Fotógrafo clica em cadastro de equipamentos;
4. Sistema exibe campos de cadastro;
5. Fotógrafo preenche os campos de cadastro;
6. Sistema valida as informações inseridas;
7. Sistema retorna a mensagem "Cadastro realizado com sucesso".
```
### Fluxo alternativo
```
6.1. Sistema valida as informações e encontra uma inconsistência nos dados inseridos;
6.2. Sistema exibe uma mensagem de erro para o fotógrafo dizendo que as informações estão inconsistentes;
6.3. Sistema retorna para o fluxo principal, passo 4.
```

# CSU002 - Agenda Sessão
_Feito por Juan Lira_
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
 <td>Vontade do cliente em fazer uma sessão de fotos em específico</td>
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

### Fluxo principal
```
1. Cliente seleciona o agendamento de sessão na página inicial
2. Cliente preenche informações a respeito de como deseja que sua sessão aconteça
3. Sistema faz a validação dos dados preenchidos pelo cliente
4. Sistema apresenta sugestões com base na sessão descrita pelo cliente
5. Cliente escolhe com quem deseja fazer a sessão de fotos
6. Sistema exibe os dados preenchidos pelo cliente
7. Cliente confirma os dados de agendamento
8. Sistema exibe mensagem de sucesso, e informa que o ator deve aguardar.
```
### Fluxo alternativo
```
3.1. Sistema verifica incoerência nos dados preenchidos.
3.2. Sistema informa a inconsistência dos dados
3.3. Sistema realiza retorno ao passo 2 do fluxo principal
```
# CSU003 - Avaliar sessão
_Feito por Pedro Henrique Barbieri_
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

### Fluxo principal
```
1. Fotógrafo abre a aba de sessões no aplicativo;
2. Sistema busca e exibe todas as sessões do fotógrafo;
3. Fotógrafo seleciona uma sessão pendente de avaliação;
4. Sistema busca e exibe todas as informações sobre a sessão;
5. Fotógrafo analisa a especificação da sessão;
6. Fotógrafo aceita trabalhar na sessão;
7. Sistema agenda a sessão.
```
### Fluxo alternativo
```
6.1. Fotógrafo rejeita trabalhar na sessão;
6.2. Sistema não agenda a sessão.
```

# CSU004 - Cancelar sessão
_Feito por Henrique Costa_

<table>

<tr>
 <th>Ator(es)</th>
 <td>Cliente ou Fotógrafo (Prestador de serviço)</td>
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

### Fluxo principal - Fotógrafo
```
1. Fotógrafo abre a aba de sessões no aplicativo;
2. Sistema busca e exibe todas as sessões do fotógrafo;
3. Fotógrafo acessa sessão que deseja cancelar;
4. Sistema exibe informações da sessão;
5. Fotógrafo clica em "Cancelar sessão";
6. Sistema mostra tela de confirmação de cancelamento;
7. Fotógrafo clica em "Confirmar cancelamento";
8. Sistema cancela sessão.
```
### Fluxo principal - Cliente
```
1. Cliente abre a aba de sessões no aplicativo;
2. Sistema busca e exibe todas as sessões do cliente;
3. Cliente acessa sessão que deseja cancelar;
4. Sistema exibe informações da sessão;
5. Cliente clica em "Cancelar sessão";
6. Sistema mostra tela de confirmação de cancelamento;
7. Cliente clica em "Confirmar cancelamento";
8. Sistema cancela sessão.
```

# CSU005 - Feedback
_Feito por Pedro Henrique B L Barbieri_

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

### Fluxo principal
```
1. Sistema envia um feedback para a sessão
2. Ator avalia a sessão
3. Sistema guarda o feedback do Ator no banco de dados
4. Sistema calcula e forma a nota de avaliação do Ator
```
### Fluxo alternativo
```
1. Ator rejeita e não faz o feedback da sessão
2. Sistema não forma a nota de avaliação
```