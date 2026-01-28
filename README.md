<img width="995" height="1005" alt="image" src="https://github.com/user-attachments/assets/7114cc4c-d7a4-415a-9927-b29a90c720ef" />


<img width="1899" height="242" alt="image" src="https://github.com/user-attachments/assets/2e0c2aa7-cccf-4a67-bbbc-42814b418ca9" />



🐘 CRUD de Clientes com Persistência em Sessão
Este projeto é um sistema simples de CRUD (Create, Read, Update, Delete) desenvolvido em PHP puro. Ele demonstra como gerenciar dados em memória utilizando a superglobal $_SESSION, permitindo que os dados persistam enquanto o navegador estiver aberto, sem a necessidade de um banco de dados externo.

🚀 Funcionalidades
Cadastro de Clientes: Adiciona nome e e-mail à lista.

Listagem Dinâmica: Exibe todos os registros salvos em uma tabela HTML.

Edição de Registros: Recupera os dados de um cliente para o formulário para permitir atualização.

Persistência em Sessão: Os dados não são perdidos ao recarregar a página (enquanto a sessão durar).

🛠️ Tecnologias Utilizadas
PHP 8.x: Lógica de backend e gerenciamento de estado.

HTML5: Estrutura do formulário e tabela.

CSS3: Estilização (referenciada via estilo.css).

📋 Como Funciona a Lógica
O sistema utiliza a função session_start() para criar um espaço de armazenamento no servidor vinculado ao usuário.

Criação/Atualização: O script verifica se o campo id (oculto) está preenchido. Se estiver vazio, adiciona um novo item ao array; se contiver um índice, sobrescreve o item correspondente.

Leitura: Um loop foreach percorre a matriz $_SESSION['clientes'] para gerar as linhas da tabela.

Edição: Ao clicar em "Editar", o ID é passado via método GET, o script busca os dados na sessão e preenche automaticamente o formulário.

💻 Como Rodar o Projeto
Certifique-se de ter um servidor local instalado (XAMPP, WAMP, Laragon ou o próprio servidor embutido do PHP).

Clone ou baixe os arquivos para a pasta do servidor (ex: htdocs).

Certifique-se de que o arquivo se chama matriz.php (conforme definido no header do código).

Acesse no navegador:

Bash
http://localhost/nome-da-sua-pasta/matriz.php
