# Casos de uso completos
### Login - CDU002
* **Pré-requisito:** Ter uma conta no sistema
* **Ator principal:** Usuário
* **Interessados:**
* * Usuário deseja utilizar as funcionalidades da aplicação
* **Garantia de sucesso:** Usuário entra na sua conta
* **Fluxo Principal:**
* * Usuário informa seu e-mail e sua senha
* * Sistema verifica se o e-mail existe no sistema
* * Sistema verifica se a senha informada é a mesma senha vinculada aquele e-mail
* * Sistema permite o acesso do usuário a sua conta
* **Fluxo Alternativo:**
* 1. E-mail não existe no sistema
* * * Sistema pede para que o usuário informe um e-mail ou senha válidos
* 2. Senha informada não está vinculada ao e-mail informado
* * * Sistema pede para que o usuário informe um e-mail ou senha válidos

### Edição de conta - CDU004
* **Pré-requisito:** Ter uma conta no sistema
* **Ator principal:** Usuário
* **Interessados:**
* * Usuário deseja fazer modificações na sua conta
* **Garantia de sucesso:** Usuário modifica suas informações
* **Fluxo Principal:**
* * Usuário acessa a funcionalidade de Edição de conta
* * Usuário informa novo nome para conta
* * Usuário informa novo e-mail para conta
* * Usuário informa nova senha para conta
* * Sistema exige que o usuário informe seu e-mail e senha atual para confirmação
* * Sistema realiza as modificações

### Busca - CDU006
* **Ator principal:** Usuário
* **Interessados:**
* * Usuário deseja pesquisar por uma Startup ou membro
* **Garantia de sucesso:** Usuário obtém informações do que procurava
* **Fluxo Principal:**
* * A funcionalidade "Busca" é acessada
* * Usuário informa o termo de busca
* * Sistema checa se o termo existe no banco de dados
* * Sistema exibe as informações referentes ao termo buscado
* **Fluxo Alternativo:**
* 1. Termo não existe no banco de dados
* * * Sistema informa que não encontrou nada

### Notificar - CDU011
* **Pré-requisito:** Ter uma conta no sistema
* **Ator principal:** Sistema
* **Interessados:**
* * Usuário deseja receber informações sem ter que entrar no aplicativo
* **Garantia de sucesso**: O aplicativo envia notificação quando algo relacionado ao usuário acontece no sistema
* **Fluxo Principal:**
* * Sistema notifica o usuário dos seguintes ocorridos:
* * * Alguma apresentação está próxima
* * * Reunião está próxima
* * * Mensagem do Líder do grupo
* * * Realocação e/ou remoção de Membros

# Casos de uso informais
* ### Associação ao Usuário - CDU009
Para que não aconteça de uma pessoa ser removida ou realocada sem um aviso prévio por um líder e essas requisições entrem na conta de outro usuário, o sistema faz uma associação entre o id do usuário e o usuário para evitar que esses erros aconteçam. 

* ### Consultar Disponibilidade de um Protótipo - CDU010
Caso um coordenador queira saber quais protótipos estão disponíveis e de quais Startups são esses protótipos, ele pode consultar o sistema e verificar se as Startups tem alguma MVP.

* ### Gerar Relatórios e Análises - CDU012
O sistema pode gerar um relatório com análises de todos os novos integrantes e integrantes removidos, apresentando o nome, tipo de membro e nome contato desses usuários.

# Casos de uso resumidos
* ### Criação de conta - CDU001
1. Usuário informa o e-mail
1. Usuário informa nome completo
1. Usuário informa nome de exibição
1. Usuário informa a senha
1. Usuário informa, novamente, a senha para confirmação
1. Usuário aceita os termos e condições do cadastro
1. Sistema cadastra o usuário

* ### Remoção de conta - CDU005
1. Usuário acessa a opção "Excluir conta".
1. Sistema abre uma janela e pede para que o usuário informe seu e-mail e senha.
1. Sistema exclui a conta do usuário.

* ### Adicionar Membro - CDU007
1. o Líder seleciona a opção "Adicionar Membro a Startup" na página de Startup.
1. Sistema adiciona o membro a Startup.

* ### Realocar Membro - CDU008
1. O Líder informa nome do Membro e o tipo de membro
1. O Líder informa para que time ele vai ser realocado
1. Sistema registra o seu novo Tipo de Membro

# Diagramas de caso de uso
## Criação de conta
![image](https://github.com/user-attachments/assets/69a9bea1-6103-4c49-b84d-d910d4286d90)

## Login 
![image](https://github.com/user-attachments/assets/5cf76e83-98dd-4134-a360-39013f04844c)
