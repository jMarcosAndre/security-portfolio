# Caso 03: Phishing "Bradesco Livelo" com Infraestrutura VPS e Corpo em Base64

**Data da investigação:** [02/10/2026]
**Fonte:** Amostra real de campanha de phishing direcionada a clientes Bradesco/Livelo
**Classificação final:** Phishing confirmado, Severidade Alta

> Nota de redação: o texto exato do assunto, screenshots do corpo do e-mail e a amostra `.eml` bruta foram omitidos a pedido do detentor da marca. Todos os indicadores técnicos, análise de header, mapeamento de infraestrutura e metodologia de investigação permanecem completos.

## Contexto

E-mail em português, com assunto alegando que o cartão do destinatário possuía pontos de fidelidade Livelo expirando no mesmo dia, se passando por comunicado oficial conjunto do Bradesco e do programa Livelo. Remetente exibido: "BANCO DO BRADESCO LIVELO <banco.bradesco@atendimento[.]com[.]br>". O e-mail induz o destinatário a clicar em um botão de "Resgatar Agora" antes da suposta expiração, sob risco de perda dos pontos.

## Investigação

**Indicadores críticos:**

- Remetente falsificado: o campo From exibe `banco.bradesco@atendimento[.]com[.]br`, mas o Return-Path revela `root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06`, hostname padrão de um droplet DigitalOcean recém-provisionado (1 vCPU, 1GB RAM, datacenter SFO3), sem nenhuma relação com a infraestrutura de e-mail do Bradesco.
- Envio executado como root na VPS: o header `Received` confirma `Postfix, from userid 0`, ou seja, o Postfix foi invocado diretamente pelo usuário root do servidor Linux para gerar e disparar o e-mail, padrão típico de infraestrutura efêmera montada especificamente para a campanha.
- IP de origem `137[.]184[.]34[.]4`, pertencente ao AS14061 (DigitalOcean), reforçando que o envio partiu de VPS, não de servidor de e-mail institucional.
- Autenticação falha/incompleta: SPF `temperror`, DKIM `none` (sem assinatura), DMARC `temperror` (não avaliado por depender do resultado do SPF).
- Telemetria Microsoft já sinalizava risco: `X-MS-Exchange-Organization-SCL: 5` e `BCL: 9` (Bulk Complaint Level 9), classificando a mensagem como spam em massa não autenticado antes mesmo da análise manual.
- Corpo da mensagem em Base64 (`Content-Transfer-Encoding: base64`): técnica de ofuscação que dificulta leitura por filtros baseados em correspondência de texto simples, exigindo decodificação manual para análise completa do HTML.
- Link de ação mascarado: após decodificação do corpo, todos os botões de call-to-action ("Resgatar Agora", "Clique aqui") e recursos de imagem apontavam para `hxxps://blog1seguimentmydomaine2bra[.]me/`, domínio sem nenhuma relação com `bradesco.com.br` ou `livelo.com.br`.

**Indicadores de engenharia social:**

- Gatilho de urgência quantificado: valor específico de pontos e prazo de expiração no mesmo dia, tática mais persuasiva que um alerta genérico.
- Marca duplamente personificada: Bradesco e Livelo simultaneamente, ampliando a superfície de confiança explorada em um único e-mail.
- Saudação genérica/ausência de personalização, consistente com campanha de disparo em massa, não ataque direcionado.

**Mapeamento MITRE ATT&CK:**

- T1566.002 (Phishing: Spearphishing Link): entrega via link malicioso embutido, disfarçado de resgate de pontos.
- T1204.001 (User Execution: Malicious Link): execução depende da ação da vítima ao clicar em "Resgatar Agora", visando coleta de credenciais bancárias.
- T1036 (Masquerading): personificação das marcas Banco Bradesco e Livelo.
- T1584 (Compromised Infrastructure): disparo via usuário root em droplet VPS DigitalOcean (`ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` / `137[.]184[.]34[.]4`).

## IOCs (defangeados)

| Tipo | Indicador | Origem | Confiança |
|---|---|---|---|
| URL | `hxxps://blog1seguimentmydomaine2bra[.]me/` | Link do corpo decodificado | Alta |
| Domínio | `blog1seguimentmydomaine2bra[.]me` | HTML decodificado | Alta |
| IPv4 | `137[.]184[.]34[.]4` | Header MTA | Média-Alta |
| E-mail | `banco.bradesco@atendimento[.]com[.]br` | From | Média-Alta |
| Return-Path | `root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` | Header | Alta |
| Message-ID | `<20230919183549.39DEA3F725@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06>` | Header | Alta |

## Conclusão

Classificação: **Phishing confirmado, Severidade Alta**.

A incoerência entre o remetente exibido (Bradesco) e a infraestrutura técnica real de envio (VPS DigitalOcean operada como root), somada à ofuscação do corpo via Base64, à falha de autenticação (SPF/DMARC temperror, DKIM ausente) e aos indicadores clássicos de engenharia social (urgência quantificada, personificação dupla de marca), caracteriza campanha de phishing de credenciais bancárias, com risco direto de comprometimento financeiro caso a vítima interaja com o link.

## Recomendações de contenção

- Bloquear o domínio `blog1seguimentmydomaine2bra[.]me` em proxy, DNS e firewall de perímetro.
- Bloquear mensagens originadas de `banco.bradesco@atendimento[.]com[.]br`.
- Buscar nos logs de e-mail pelo Message-ID e pelo IP `137[.]184[.]34[.]4`, e caçar por outros remetentes seguindo a convenção `root@ubuntu-s-*` de droplet, indicando possível reuso da mesma infraestrutura em outras campanhas.
- Caso algum usuário tenha clicado/submetido dados: reset imediato de credenciais bancárias e do portal Livelo, e contato com o time antifraude da instituição financeira.

> Este caso foi aprofundado no [Relatório de Inteligência 01](../threat-intelligence/cti-01-golpe-pontos-livelo.md), que revisa o mapeamento ATT&CK e avalia a campanha como um todo.

## O que aprendi

A combinação de infraestrutura VPS descartável, operada diretamente como root, com corpo de e-mail codificado em Base64, representa um padrão mais sofisticado que os Casos 01 e 02: o atacante não depende de comprometer um site de terceiro (como no Caso 01), mas provisiona sua própria infraestrutura efêmera sob demanda, reduzindo o tempo de exposição de cada campanha e dificultando o bloqueio reativo baseado só em reputação de domínio. Reforça a importância de olhar o Return-Path, o header `Received` e o hostname de origem, não só o campo From exibido, para identificar esse tipo de infraestrutura descartável, além do valor de correlacionar o Message-ID para caça de campanha em escala.
