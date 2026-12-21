# Preparação do laboratório

## O que foi utilizado

Para estudar o funcionamento do Kali Linux e do Medusa, a proposta é utilizar máquinas virtuais no VirtualBox.

Os programas e sistemas previstos são:

- **VirtualBox:** programa utilizado para criar e executar máquinas virtuais.
- **Kali Linux:** sistema que será utilizado para estudar as ferramentas de segurança.
- **Metasploitable 2:** máquina com falhas de segurança criada para fins de estudo.
- **DVWA:** aplicação web utilizada para praticar e estudar vulnerabilidades.

## Configuração da rede

Como o Metasploitable 2 possui vulnerabilidades de propósito, é importante manter o ambiente separado da rede doméstica e da internet.

A ideia é configurar as máquinas em uma rede virtual isolada, utilizando as opções Host-only ou Internal Network do VirtualBox.

Antes de começar os testes, é importante:
- Verificar se as duas máquinas estão na mesma rede virtual.
- Identificar o endereço IP de cada máquina.
- Conferir se existe comunicação entre elas.
- Evitar conectar a máquina vulnerável diretamente à internet ou utilizar o modo Bridge.

## Memória e desempenho

Considerando um computador com 16 GB de memória RAM, uma configuração inicial possível seria:

- **Kali Linux:** entre 2 e 4 GB de RAM e 2 CPUs.
- **Metasploitable 2:** aproximadamente 1 GB de RAM e 1 CPU.

Essas configurações podem ser ajustadas dependendo do desempenho do computador.