



# Radar
  
Modulo para interagir com o Radar a partir do Rocketbot por meio da API REST.  

*Read this in other languages: [English](Manual_radar.md), [Português](Manual_radar.pr.md), [Español](Manual_radar.es.md)*
  
![banner](imgs/Banner_radar.jpg)
## Como instalar este módulo
  
Para instalar o módulo no Rocketbot Studio, pode ser feito de duas formas:
1. Manual: __Baixe__ o arquivo .zip e descompacte-o na pasta módulos. O nome da pasta deve ser o mesmo do módulo e dentro dela devem ter os seguintes arquivos e pastas: \__init__.py, package.json, docs, example e libs. Se você tiver o aplicativo aberto, atualize seu navegador para poder usar o novo módulo.
2. Automático: Ao entrar no Rocketbot Studio na margem direita você encontrará a seção **Addons**, selecione **Install Mods**, procure o módulo desejado e aperte instalar.  


## Descrição do comando

### Conexão com Radar
  
Insira os dados para a conexão
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|E-mail|E-mail do usuário|user@rocketbot.com|
|ApiToken|Api Token para validar o usuário|dc79a6bc-de3c-5bc7-a877-712bea708d8f|
|Url|URL para se-conectar com Radar|https://api.somosradar.com/v1|
|Sessão|Nome da Sessão|Session|
|Tempo de espera opcional (segundos)|Tempo máximo de espera pela resposta do Radar, em segundos. Padrão 60.|60|
|Atribuir resultado à variável|Resultado da conexão|Variable|

### Conexão com Radar
  
Insira os dados para obter o saldo
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Sessão|Nome da Sessão|Session|
|Atribuir resultado à variável|Resultado da conexão|Variable|

### Conexão com Radar
  
Insira os dados para criar uma nova transação
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|RUT|RUT número do usuário|15380535-0|
|Nome|Nome do usuário|Bruce Wayne|
|E-mail|E-mail do usuário|bruce@wayne.com|
|Numero SBIF|Número SBIF do banco do usuário|037|
|Numero de conta|Número da conta bancária do usuário|3680210608|
|Mensagem para o destinatário|Mensagem que será enviada com a transação ao destinatário|Pago correspondiente a semana 41|
|Valor a transferir|Valor a ser enviado na transferência|15000|
|Sessão|Nome da Sessão|Session|
|Atribuir resultado à variável|Resultado da conexão|Variable|
