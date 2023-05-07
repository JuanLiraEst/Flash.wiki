📌# CSU001 - Cadastrar equipamento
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


#📌 CSU002 - Agenda Sessão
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


#📌 CSU003 - Avaliar sessão
_Feito por Henrique Costa_
### Fluxo principal
```
1. Ator analisa a especificação da sessão;
2. Ator aceita trabalhar na sessão;
3. Sistema agenda a sessão.
```
### Fluxo alternativo
```
2.1. Ator rejeita trabalhar na sessão;
2.2. Sistema redirecionado ao fluxo principal do CSU002 (Agendar sessão), etapa X.
```

#📌 CSU004 - Cancelar sessão
_Feito por Henrique Costa_
### Fluxo principal
```

```
### Fluxo alternativo
```

```

#📌 CSU005 - Feedback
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