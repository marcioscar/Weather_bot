## ChatBot 
O _Chatbot_ tem como função trazer a temperatura de qualquer cidade brasileira através de um _Bot_ feito no Telegram. Para executar o _ChatBot_ o usuário entra com o nome e estado da cidade a ser pesquisada e o Bot retorna a temperatura atual usando a _OpenWheather_ _API_.
## Importação
Para importar a automação para o N8N deve-se abrir uma nova automação e importar o arquivo JSON, depois de importado entrar com as credenciais do OpenWheather API e do Telegram.
## Credenciais
### OpenWheather
1. No nó **HTTP Request**, em vez de colocar a chave no campo `appid` nos parâmetros a ser mandado manualmente, vá em **Authentication** e selecione **Generic Credential Type**.
2. Escolha **Query Auth**.
3. Clique em **Create New Credential**.
4. Configure assim:
	- **Name:** `appid`
	- **Value:** `SUA_CHAVE_AQUI`
### Telegram
No Telegram para inserir a credencial entre no nó do Telegram vé em credencial, criar nova credencial e coloque a sua credencial do Telegram que deve ser criada _BotFather_, quando se cria um novo _bot_ o Telegram retorna um _Access Token_ esse token deve ser inserido no campo _Acces Token_ do nó do Telegram no _n8n_

# Weather_bot
