# Desafios técnicos e soluções

Problemas reais encontrados durante a montagem do laboratório, com a causa identificada e a solução aplicada. Registrar isso faz parte do trabalho: no SOC, boa parte do tempo vai para entender por que uma fonte de log ou um serviço não está funcionando.

| # | Problema | Causa | Solução |
|---|---|---|---|
| 1 | Console da VM Victim abria com tela preta | Controlador gráfico VMSVGA incompatível com o Ubuntu Server nessa configuração | Troca do controlador para VBoxVGA nas configurações da VM; acesso do dia a dia passou a ser feito por SSH a partir do host |
| 2 | Binários do Kali falhavam com `cannot execute binary file` | Imagem de terceiros incompatível com a arquitetura da VM | VM recriada do zero com a ISO oficial do Kali Linux (64-bit) |
| 3 | Agente da Victim não se registrava no Manager | Versões diferentes: agente 4.14.7 e Manager 4.9.2 (o Manager não aceita agente mais novo) | Manager atualizado para 4.14.7 via `apt`, em vez de reinstalar pelo script |
| 4 | `wazuh-indexer` não iniciava | Erro de permissão no diretório temporário do Java, ligado ao `PrivateTmp` do systemd | Ajuste do diretório temporário usado pelo Java do indexer para um caminho com permissão correta, seguido de reinício do serviço |
| 5 | Indexer parou e o dashboard ficou sem dados | Disco da Manager em 100% | Limpeza do cache do `apt` (`sudo apt-get clean`) e disco redimensionado de 20 GB para 40 GB |
| 6 | Ataques de SQL Injection não geravam alerta | O log do Apache ficava dentro do container do DVWA, invisível para o agente | Container recriado com o log exposto ao host por volume (`-v /var/log/dvwa-apache:/var/log/apache2`) e fonte `localfile` configurada no agente (ver [setup.md](./setup.md), itens 3 e 4) |

## Lições aprendidas

- **Verifique versões antes de instalar componentes de um SIEM.** Manager e agentes precisam ser compatíveis, e a ordem de atualização importa.
- **Fonte de log configurada não é fonte de log funcionando.** Sempre confirme que o evento chega ao SIEM antes de concluir que a regra falhou.
- **Monitore o disco do servidor do SIEM.** O indexer é o primeiro a parar quando o espaço acaba, e o sintoma aparece como "dashboard vazio".
