![Diagrama de Domínio](https://raw.githubusercontent.com/JuanLiraEst/Flash/main/imagens/diagramas/dominio.png)

# Classe Flash
Armazena dados necessários para o papel de supervisor que a empresa possui.
<table>
<tr><th>Atributo</th><th>Descrição</th></tr><tr>
<td>razao_social</td>
<td>razão social da empresa</td></tr>

<tr><td>id_sessao</td>
<td>código da sessão</td></tr>

<tr><td>id_pgto</td>
<td>código do pagamento</td></tr>
</table>

# Classe Agendamento
Armazena informações do agendamento de sessão.
<table>
<tr><th>Atributo</th><th>Descrição</th></tr><tr>
<td>id_sessao</td>
<td>código da sessão</td></tr>

<tr><td>data</td>
<td>data agendada para a sessão, com dia, mês e ano</td></tr>

<tr><td>local</td>
<td>localização da sessão</td></tr>

<tr><td>hora</td>
<td>horário marcado para a sessão</td></tr>

<tr><td>fotógrafo</td>
<td>nome completo do fotógrafo escolhido</td></tr>

<tr><td>tipo_sessao</td>
<td>tipo de sessão escolhido</td></tr>
</table>


# Classe Sessão
Guarda detalhes da sessão.
<table>
<tr><th>Atributo</th><th>Descrição</th></tr><tr>
<td>id_sessao</td>
<td>código da sessão</td></tr>

<tr><td>data</td>
<td>data agendada para a sessão, com dia, mês e ano</td></tr>

<tr><td>hora</td>
<td>horário marcado para a sessão</td></tr>

<tr><td>local</td>
<td>localização da sessão</td></tr>
</table>


# Classe Cliente
Mantém os dados do cliente.
<table>
<tr><th>Atributo</th><th>Descrição</th></tr><tr>
<td>nome</td>
<td>nome completo do cliente</td></tr>

<tr><td>e-mail</td>
<td>endereço de e-mail do cliente</td></tr>
</table>


# Classe Fotógrafo
Mantém os dados do fotógrafo.
<table>
<tr><th>Atributo</th><th>Descrição</th></tr><tr>
<td>nome</td>
<td>nome completo do fotógrafo</td></tr>

<tr><td>e-mail</td>
<td>endereço de e-mail do fotógrafo</td></tr>

<tr><td>formacao</td>
<td>formação acadêmica/background do fotógrafo</td></tr>
</table>


# Classe Cadastro de Equipamento
Armazena informações a respeito do equipamento a ser usado pelo fotógrafo nas sessões.
<table>
<tr><th>Atributo</th><th>Descrição</th></tr><tr>
<td>camera</td>
<td>câmera que será usada pelo fotógrafo</td></tr>

<tr><td>lente</td>
<td>tipo de lente que será aplicada na câmera</td></tr>
</table>


# Classe Feedback
Informações sobre a avaliação da sessão.
<table>
<tr><th>Atributo</th><th>Descrição</th></tr><tr>
<td>nota</td>
<td>nota de avaliação</td></tr>

<tr><td>observacoes</td>
<td>comentário(s) adicional(is) sobre a sessão</td></tr>
</table>


# Classe Pagamento
Armazena dados do pagamento da sessão.
<table>
<tr><th>Atributo</th><th>Descrição</th></tr><tr>
<td>id_pgto</td>
<td>código de pagmento</td></tr>

<tr><td>valor</td>
<td>valor da sessão</td></tr>

<tr><td>forma pagamento</td>
<td>forma usada como pagamento do valor da sessão</td></tr>

<tr><td>data</td>
<td>data em que o pagamento foi realizado</td></tr>
</table>
