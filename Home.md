📖 Wiki do Projeto de Testes do Swag Labs com Robot Framework
Bem-vindo à documentação oficial do projeto de testes automatizados do Swag Labs utilizando Robot Framework! Aqui você encontrará todas as informações necessárias para entender, configurar, executar e contribuir com os testes.

📌 1. Visão Geral
🎯 Objetivo do Projeto
Este projeto tem como objetivo automatizar os testes do Swag Labs utilizando Robot Framework e SeleniumLibrary/BrowserLibrary, garantindo que os principais fluxos do sistema sejam validados de forma eficiente.

🛠 Tecnologias Utilizadas
Robot Framework
SeleniumLibrary (para automação web)
BrowserLibrary (para automação moderna com Playwright)
Python
GitHub Actions (para integração contínua e execução automatizada)
📂 Estrutura do Projeto
arduino
Copiar
Editar
📦 swag-labs-tests  
 ┣ 📂 tests  
 ┃ ┣ 📜 login.robot  
 ┃ ┣ 📜 produtos.robot  
 ┃ ┣ 📜 checkout.robot  
 ┃ ┗ 📜 finalizar_compra.robot  
 ┣ 📂 resources  
 ┃ ┣ 📜 keywords.robot  
 ┃ ┣ 📜 locators.yaml  
 ┃ ┣ 📜 config.yaml  
 ┃ ┗ 📜 credentials.yaml  
 ┣ 📂 results  
 ┃ ┗ 📜 (Relatórios gerados após a execução)  
 ┣ 📜 README.md  
 ┣ 📜 .gitignore  
 ┗ 📜 requirements.txt  
⚙️ 2. Configuração do Ambiente
🖥 Requisitos
Antes de iniciar, certifique-se de ter os seguintes itens instalados:

Python 3.8+
pip
Google Chrome (ou outro navegador suportado)
Chromedriver (caso utilize Selenium)
Node.js (caso utilize BrowserLibrary)
📥 Instalação do Robot Framework e Bibliotecas
Para instalar as dependências do projeto, execute:

sh
Copiar
Editar
pip install -r requirements.txt
Se quiser instalar manualmente:

sh
Copiar
Editar
pip install robotframework  
pip install robotframework-seleniumlibrary  
pip install robotframework-browser  
🚀 3. Execução dos Testes
▶️ Rodar os testes localmente
Para executar os testes, basta rodar o seguinte comando na raiz do projeto:

sh
Copiar
Editar
robot -d results tests/
▶️ Rodar testes individuais
sh
Copiar
Editar
robot -d results tests/login.robot
▶️ Rodar os testes no GitHub Actions
Os testes são executados automaticamente via GitHub Actions sempre que houver um push na branch main.

📋 4. Cenários de Teste
Aqui estão os principais cenários de teste implementados:

Login com sucesso

Dado que o usuário esteja na página de login
Quando o usuário realiza o login com credenciais válidas
Então o usuário será redirecionado para a página de produtos
Selecionar Produto

Dado que o usuário está na página de produtos
Quando o usuário clica em um produto específico
Então o usuário será redirecionado para a página de detalhes do produto
Adicionar Produto ao Carrinho

Dado que o usuário está na página de detalhes do produto
Quando o usuário clica no botão "Add to cart"
Então o produto será adicionado ao carrinho
Clicar em Checkout

Dado que o usuário está na página do carrinho com produtos
Quando o usuário clica no botão "Checkout"
Então o usuário será redirecionado para a página de preenchimento de informações
Preencher Informações de Envio

Dado que o usuário está na página de informações de envio
Quando o usuário preenche os campos e clica no botão "Continue"
Então o usuário será redirecionado para a tela "Checkout: Overview"
Finalizar Compra

Dado que o usuário está na tela "Checkout: Overview"
Quando o usuário clica no botão "Finish"
Então a mensagem "Thank you for your order!" será exibida
Retornar à Página Inicial

Dado que o usuário está na tela de confirmação "Checkout Complete"
Quando o usuário clica no botão "Back Home"
Então o usuário será redirecionado para a página home
🔑 5. Palavras-chave Personalizadas
O projeto utiliza palavras-chave personalizadas para facilitar a automação. Aqui estão algumas delas:

robot
Copiar
Editar
*** Keywords ***
Dado que o usuário esteja na página de login
    Open Browser    ${config.url}    ${config.browser}
    Wait Until Element Is Visible    ${loc.login_button}

Quando o usuário realiza o login com credenciais válidas
    Input Text    ${loc.username_field}    ${cred.username}
    Input Text    ${loc.password_field}    ${cred.password}
    Click Button  ${loc.login_button}

Então o usuário será redirecionado para a página de produtos com sucesso
    Wait Until Element Is Visible    ${loc.products_title}
    Page Should Contain    Products
As variáveis vêm dos arquivos YAML:

config.yaml: Configurações do ambiente
credentials.yaml: Usuário e senha de teste
locators.yaml: Seletores da interface
📊 6. Relatórios e Logs
Os relatórios são gerados automaticamente na pasta results/.

Relatório HTML: results/report.html
Log de execução: results/log.html
Para abrir o relatório após a execução:

sh
Copiar
Editar
open results/report.html
❌ 7. Erros Comuns e Soluções
🚨 Problemas ao rodar os testes?
Elemento não encontrado?

Certifique-se de que os seletores no locators.yaml estão corretos
Use Wait Until Element Is Visible para garantir que o elemento esteja carregado
Timeout ao carregar a página?

Tente aumentar o tempo de espera com Set Selenium Timeout 10s
Erro ao abrir o navegador?

Verifique se o chromedriver está instalado corretamente
🤝 8. Contribuição
Quer contribuir com melhorias? Siga os passos:

Fork este repositório
Crie uma branch para sua feature (git checkout -b minha-feature)
Adicione seus testes/melhorias
Faça um commit (git commit -m "Adicionei um novo teste para X")
Envie um Pull Request
🔗 9. Links Importantes
🔹 Swag Labs → https://www.saucedemo.com/
🔹 Robot Framework → https://robotframework.org/
🔹 SeleniumLibrary → https://github.com/robotframework/SeleniumLibrary
🔹 Documentação Oficial → https://robotframework.org/