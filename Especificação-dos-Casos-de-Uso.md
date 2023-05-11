# CSU001 - Cadastrar equipamento
_Feito por Henrique Costa_
### Fluxo principal
```
1. Ator preenche as informações sobre seus equipamentos no sistema;
2. Sistema analisa as informações inseridas e envia um e-mail de confirmação de cadastro de equipamento para o ator;
3. Sistema armazena as informações inseridas num banco de dados;
4. Sistema exibe mensagem de sucesso para o ator.
```
### Fluxo alternativo
```
2.1. Sistema analisa as informações e encontra uma inconsistência nos dados inseridos;
2.2. Sistema exibe uma mensagem de erro para o ator dizendo que as informações estão inconsistentes;
2.3. Sistema retorna para o fluxo principal, passo 1.
```


# CSU002 - Agenda Sessão
_Feito por Juan Lira_
### Fluxo principal
```
1. Ator preenche informações a respeito de como deseja que sua sessão aconteça
2. Sistema apresenta sugestões com base na sessão descrita pelo cliente
3. Ator escolhe com quem deseja fazer a sessão de fotos
4. Sistema exibe mensagem de sucesso, e informa que o ator deve aguardar.

```
### Fluxo alternativo
```
2.1. Sistema verifica incoerência nos dados preenchidos.
2.2. Sistema informa a inconsistência dos dados
2.3. Sistema realiza retorno ao passo 1 do fluxo principal
```


# CSU003 - Avaliar sessão
_Feito por Henrique Costa_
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
6.1. Ator rejeita trabalhar na sessão;
6.2. Sistema não agenda a sessão.
```

# CSU004 - Cancelar sessão
_Feito por Henrique Costa_
### Fluxo principal
```
1. Ator A opta por cancelar a sessão;
2. Ator A informa os motivos do cancelamento;
3. Sistema registra pedido de cancelamento;
4. Sistema informa ator B sobre o cancelamento;
5. Ator B informa que não houve problemas;
6. Sistema registra ausência de problemas;
7. Sistema informa ambos os atores sobre o cancelamento;
8. Sistema cancela a sessão.
```
### Fluxo alternativo
```
5.1. Ator B informa que houve problemas;
5.2. Sistema armazena informações sobre o problema.
5.3. Sistema informa ator A sobre o problema e a solução.
5.4. Ator A concorda com a solução;
5.5. Sistema informa ambos os atores que o problema foi resolvido;
5.6. Sistema retorna para o passo 7 do fluxo principal.
```

# CSU005 - Feedback
_Feito por Pedro Henrique B L Barbieri_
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