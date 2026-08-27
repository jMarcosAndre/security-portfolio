# Desafios Técnicos e Soluções

Registro dos principais problemas encontrados durante o setup — parte
importante do processo de aprendizado, já que refletem situações reais que
um analista/engenheiro de segurança encontra ao operar um SIEM.

## 1. Erro de indentação YAML no netplan
Configuração de rede das VMs via netplan exigiu atenção rigorosa à indentação
do arquivo YAML — erros sutis de espaçamento quebravam a configuração de rede.

## 2. Problema de exibição no VirtualBox
Tela em branco/travada nas VMs resolvida trocando o controlador gráfico de
VMSVGA para VBoxVGA nas configurações de display da máquina virtual.

## 3. Console travado — acesso via SSH
Como workaround para o problema de console gráfico, todo o gerenciamento das
VMs passou a ser feito via SSH a partir do host (PowerShell), evitando
depender da janela gráfica do VirtualBox.

## 4. Incompatibilidade de versão Wazuh (Manager x Agente)
Agente reportava versão 4.14.7 enquanto o Manager estava em 4.9.2. Resolvido
com `sudo apt-get install --only-upgrade wazuh-manager`.

## 5. Falha de inicialização do wazuh-indexer (disco cheio)
O serviço `wazuh-indexer` falhava ao iniciar por uso de 100% do disco.
Resolvido liberando ~2.9GB de cache do apt (`sudo apt-get clean`), o que
também resolveu um problema secundário de namespace `PrivateTmp` do systemd
que dependia de espaço em disco disponível.