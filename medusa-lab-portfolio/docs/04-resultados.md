# Relatório de Testes – Kali Linux e Medusa

## 1. Introdução

Neste projeto, utilizei o Kali Linux e a ferramenta Medusa para estudar e realizar testes de força bruta em um ambiente controlado, utilizando serviços e aplicações vulneráveis.

O objetivo foi entender como esse tipo de ataque funciona, identificar possíveis falhas de segurança e conhecer algumas formas de prevenção.

Foram realizados testes em três cenários: FTP, DVWA e SMB.

## 2. Teste no serviço FTP

O primeiro teste foi realizado no serviço FTP, utilizado para transferir arquivos entre computadores.

Utilizei o Medusa com uma pequena lista de senhas para verificar se seria possível encontrar uma combinação válida de usuário e senha.

**Resultado:**
- Serviço testado: FTP.
- Porta: 21.
- Usuário utilizado: `msfadmin`.
- Quantidade de tentativas: 5.
- Resultado: uma combinação válida foi encontrada.

Durante o teste, o Medusa identificou uma senha que permitiu a autenticação no serviço.

Esse resultado mostra como a utilização de senhas fracas pode facilitar o acesso indevido, principalmente quando não existem mecanismos adequados de proteção.

## 3. Teste no DVWA

O segundo teste foi realizado no DVWA, uma aplicação web criada para estudos de segurança da informação.

O objetivo foi observar o comportamento de um formulário de login diante de várias tentativas de autenticação.

**Resultado:**
- Aplicação: DVWA.
- Nível de segurança: Low.
- Quantidade de tentativas: 5.
- Resultado: uma combinação válida foi identificada.

O teste mostrou que, nesse cenário, foi possível realizar tentativas de login e identificar uma combinação válida.

Isso reforça a importância de implementar mecanismos de proteção nos formulários, como limites de tentativas, monitoramento de acessos e outras formas de controle.

## 4. Teste no serviço SMB

O terceiro teste foi realizado no serviço SMB, utilizado para compartilhar arquivos e recursos em uma rede.

Nesse cenário, foi utilizada uma pequena lista de usuários e uma única senha de teste, verificando se alguma das contas permitia a autenticação.

**Resultado:**
- Serviço testado: SMB.
- Porta: 445.
- Usuários testados: 3.
- Senhas utilizadas: 1.
- Resultado: uma combinação válida foi encontrada.

A mesma senha foi testada contra os três usuários. Esse tipo de abordagem é conhecido como *password spraying*.

O resultado demonstra como a utilização de senhas fracas pode representar um risco para a segurança de uma rede, principalmente quando o serviço SMB está acessível sem as restrições adequadas.

## 5. Medidas de prevenção

Depois de analisar os três cenários, foi possível identificar algumas medidas que ajudam a evitar esse tipo de ataque:

- Utilizar senhas fortes e evitar combinações fáceis de descobrir.
- Limitar a quantidade de tentativas de login.
- Implementar bloqueios temporários ou atrasos após várias tentativas incorretas.
- Monitorar os registros de acesso para identificar atividades suspeitas.
- Restringir o acesso aos serviços por meio de regras de firewall.
- Desativar serviços que não são utilizados.
- Utilizar protocolos mais seguros para transferência de arquivos, como SFTP.

Essas medidas ajudam a diminuir as chances de acesso não autorizado e tornam os serviços mais seguros.

## 6. Conclusão

Com a realização deste projeto, consegui entender melhor como funcionam os ataques de força bruta e como ferramentas como o Medusa podem ser utilizadas em testes de segurança.

Os testes mostraram que serviços e aplicações com senhas fr