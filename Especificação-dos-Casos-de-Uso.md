# CSU001 - Cadastrar equipamento
### Fluxo principal
```
1. Ator preenche as informações sobre seus equipamentos no sistema;
2. Sistema analisa as informações inseridas e envia um email de confirmação de cadastro de equipamento para o ator;
3. Sistema armazena as informações inseridas num banco de dados;
4. Sistema exibe mensagem de sucesso para o ator.
```
### Fluxo alternativo
```
2.1. Sistema analisa as informações e encontra uma inconsistência nos dados inseridos;
2.2. Sistema exibe uma mensagem de erro para o ator dizendo que as informações estão inconsistentes;
2.3. Sistema retorna para o fluxo principal, passo 1.
```