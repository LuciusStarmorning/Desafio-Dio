# Planejamento dos testes

Os testes foram realizados em um laboratório isolado, utilizando serviços e aplicações próprios para estudo. O objetivo foi entender como o Medusa funciona em diferentes tipos de autenticação e observar os resultados de cada teste.

## 1. FTP

O primeiro teste foi realizado em um serviço FTP, para observar como o Medusa faz tentativas de login e identifica uma combinação válida de usuário e senha.

Durante o teste, foram registrados:
- Endereço IP privado da máquina utilizada.
- Serviço FTP e porta de comunicação.
- Comando utilizado no Medusa.
- Quantidade de tentativas realizadas.
- Resultado apresentado pela ferramenta.

## 2. DVWA

O segundo teste foi feito no DVWA, uma aplicação criada para estudar vulnerabilidades em páginas web. O foco foi observar o funcionamento do formulário de login diante de várias tentativas de autenticação.

Foram observados:
- Nível de segurança configurado na aplicação.
- Resposta do formulário às tentativas de login.
- Se existia algum limite ou bloqueio após tentativas inválidas.
- Resultado do teste e registros visuais da aplicação.

## 3. SMB

O terceiro teste envolveu o serviço SMB, utilizado para compartilhamento de arquivos e recursos em uma rede. O objetivo foi observar como funciona a autenticação nesse serviço e quais riscos podem existir quando as senhas são fracas.

Durante o teste, foram registrados:
- Serviço e porta utilizados.
- Contas de teste selecionadas.
- Quantidade de tentativas realizadas.
- Resultado apresentado pela ferramenta.
- Possíveis riscos e medidas que poderiam ajudar a proteger o serviço.