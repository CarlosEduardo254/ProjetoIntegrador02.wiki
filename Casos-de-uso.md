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
1. O Líder informa nome do Membro e o tipo de membro e a Startup que vai receber a adição
1. O Sistema checa para ver se não há nada de errado
1. Sistema registra o seu novo Membro

* ### Realocar Membro - CDU008
1. O Líder informa nome do Membro e o tipo de membro
1. O Líder informa para que time ele vai ser realocado
1. Sistema registra o seu novo Tipo de Membro

# Diagramas de caso de uso
## Criação de conta
![WhatsApp Image 2025-02-06 at 14 30 22](https://github.com/user-attachments/assets/72772b1d-71d6-4252-9a27-e25ca9e6ee58)

## Login 
![WhatsApp Image 2025-02-06 at 14 41 38](https://github.com/user-attachments/assets/06325da8-a706-4a65-acbe-2fd98002905e)

## Excluir Conta
![WhatsApp Image 2025-02-06 at 15 16 51](https://github.com/user-attachments/assets/a0010deb-495a-464a-8617-075333be6763)

## Adicionar Membro
![WhatsApp Image 2025-02-06 at 15 16 51 (1)](https://github.com/user-attachments/assets/03b1192d-80ed-4153-aa5a-49ade62b6b5f)

## Realocar Membro
![WhatsApp Image 2025-02-06 at 15 20 31](https://github.com/user-attachments/assets/d4d7f74b-fffe-4fa3-82a7-6049cd4ef9f1)
