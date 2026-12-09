# Relatório de Inteligência 01: Phishing de "pontos expirando" contra clientes de bancos brasileiros

| Campo | Valor |
|---|---|
| Classificação | **TLP:CLEAR** (pode ser compartilhado livremente) |
| Data do relatório | 09/12/2026 |
| Público | Times de SOC, prevenção a fraudes e conscientização de instituições financeiras e empresas brasileiras |
| Base | Amostra real analisada no [Caso 03](../phishing-analysis/analysis-03.md) + fontes abertas |
| Confiança geral | **Moderada** |

---

## Resumo executivo

Golpes que usam o aviso falso de **pontos de cartão prestes a vencer** (Livelo, Itaú, Banco do Brasil e outros) são uma campanha recorrente contra clientes de bancos brasileiros, documentada desde pelo menos 2020 e ainda ativa em 2026. A amostra analisada mostra o modelo de operação: um servidor alugado e descartável, sem autenticação de e-mail, envia mensagens em massa com o nome de duas marcas conhecidas e um link para página falsa de coleta de credenciais.

**O que isso significa:** bloquear o domínio e o IP de uma onda não protege contra a próxima, porque essa infraestrutura é trocada a cada campanha. O que se repete, e portanto o que vale detectar, é o **comportamento**: remetente que usa o nome de um banco sem pertencer a ele, falha de autenticação, envio a partir de VPS e o texto de urgência sobre pontos.

**O que fazer:** priorizar regras de detecção baseadas em comportamento, garantir DMARC com política de rejeição nos domínios da própria marca e incluir esse golpe específico nas campanhas de conscientização.

---

## Principais julgamentos

| # | Julgamento | Confiança | Base |
|---|---|---|---|
| 1 | O golpe dos pontos expirando é uma campanha **persistente e de baixo custo**, que deve continuar em 2027 | Alta | Variações documentadas por fontes independentes de 2020 a 2026, com Livelo, Banco do Brasil, Bradesco e Itaú |
| 2 | Os operadores usam **infraestrutura própria e descartável** (VPS alugada), e não sites comprometidos | Moderada | Envio direto de um droplet DigitalOcean, como root, com hostname padrão de criação |
| 3 | Os IOCs de cada onda têm **vida útil curta** e baixo valor para bloqueio preventivo | Alta | A amostra foi gerada em 19/09/2023 (carimbo do Message-ID) e analisada em 2026; a infraestrutura dela não serve para prever a próxima |
| 4 | O objetivo é **coleta de credenciais bancárias e dados de cartão**, que viabiliza fraude direta | Moderada | Botões "Resgatar agora" levando a domínio externo, em linha com o que as fontes abertas descrevem (páginas falsas pedindo senha e dados do cartão) |
| 5 | O ataque é **em massa e oportunista**, não direcionado a pessoas ou empresas específicas | Alta | Saudação genérica, telemetria de spam em massa (BCL 9) e mesma isca relatada por milhares de usuários |

> Escala de confiança: **Alta** quando há várias fontes independentes ou evidência técnica direta; **Moderada** quando a evidência é forte, mas vem de uma amostra ou depende de interpretação; **Baixa** quando é hipótese plausível sem confirmação.

---

## Contexto da ameaça

- O phishing com tema de programa de pontos aparece em fontes abertas pelo menos desde 2020, quando a ESET registrou uma campanha de [smishing que personificava o Banco do Brasil e o programa Livelo](https://www.welivesecurity.com/pt/golpes-fraudes/?page=11).
- Em 2026 o tema continua ativo, com variações em nome do [Banco do Brasil](https://bmcnews.com.br/ultimas-noticias/o-link-voce-tem-pontos-livelo-a-expirar-e-a-nova-isca-de-golpistas-para-roubar-dados-de-clientes-do-bb/), do [Bradesco](https://monitordomercado.com.br/noticias/351780-aviso-para-quem-tem-conta-ativa-no-bradesco-em-2026/) e do [Itaú](https://monitordomercado.com.br/noticias/288207-quem-tem-conta-ativa-no-itau-precisa-saber-disso), por e-mail, SMS e WhatsApp.
- A escolha da Livelo faz sentido para o golpista: o programa foi [criado em conjunto pelo Bradesco e pelo Banco do Brasil](https://seucreditodigital.com.br/cuidado-mensagem-falsa-do-banco-do-brasil-rouba-dados-de-clientes/), o que permite atingir clientes de dois grandes bancos com a mesma isca.
- O setor bancário é o [principal alvo de phishing no Brasil](https://www.computerweekly.com/br/reportagen/Os-bancos-e-os-servicos-em-nuvem-sao-o-maior-alvo-de-golpes-digitais-no-Brasil), segundo a Netskope.

---

## Análise da amostra

### Infraestrutura

| Elemento | Observação | O que indica |
|---|---|---|
| Servidor de envio | IP `137[.]184[.]34[.]4`, AS14061 (DigitalOcean) | VPS alugada, não servidor de e-mail institucional |
| Hostname | `ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` | Nome padrão gerado na criação do droplet: o servidor nem foi configurado, sinal de uso rápido e descarte |
| Processo de envio | Postfix executado como root (`from userid 0`) | Montagem manual e improvisada |
| Autenticação | SPF `temperror`, DKIM ausente, DMARC `temperror` | Sem nenhuma tentativa de autenticar o domínio exibido |
| Domínio do link | `blog1seguimentmydomaine2bra[.]me` | Nome sem relação com as marcas, em TLD barato: domínio descartável |
| Data de criação | Message-ID com carimbo `20230919183549` | E-mail gerado em 19/09/2023 |

### Modelo Diamante

| Vértice | Descrição |
|---|---|
| **Adversário** | Não atribuído. Perfil compatível com fraude financeira de baixo custo e alto volume, comum no cenário brasileiro |
| **Capacidade** | Kit simples: envio em massa por Postfix, HTML codificado em Base64 para driblar filtros de texto e página falsa de coleta de credenciais |
| **Infraestrutura** | VPS DigitalOcean descartável para envio + domínio `.me` descartável para a página falsa |
| **Vítima** | Clientes pessoa física de Bradesco e Livelo, escolhidos em massa, sem segmentação |

### TTPs (MITRE ATT&CK)

| Técnica | Como aparece |
|---|---|
| T1583.003 Acquire Infrastructure: Virtual Private Server | Droplet alugado só para a campanha |
| T1583.001 Acquire Infrastructure: Domains | Domínio descartável para a página falsa |
| T1598.003 Phishing for Information: Spearphishing Link | Link que leva à página de coleta de credenciais |
| T1656 Impersonation | Uso simultâneo dos nomes Bradesco e Livelo |
| T1027 Obfuscated Files or Information | Corpo HTML em Base64 |

> **Nota de revisão:** no Caso 03 usei T1584 (Compromised Infrastructure). Revisando para este relatório, a evidência aponta para infraestrutura **adquirida** pelo atacante, e não comprometida de terceiros, por isso o mapeamento correto é T1583. Também troquei T1566 por T1598.003, porque o objetivo é coletar credenciais e não entregar malware.

---

## Recomendações

### Para o SOC (detecção)

Regras baseadas em comportamento, que continuam funcionando quando a infraestrutura muda:

1. **Nome de banco sem domínio do banco:** alertar quando o nome exibido do remetente contém "Bradesco", "Livelo", "Itaú", "Banco do Brasil" ou "pontos", e o domínio real não pertence à instituição.
2. **Falha de autenticação + marca:** combinar a regra 1 com SPF ou DMARC diferente de `pass`.
3. **Envio a partir de VPS:** Return-Path ou Message-ID com hostname padrão de provedores de nuvem, como `ubuntu-s-*`, ou remetente `root@`.
4. **Corpo codificado com isca de urgência:** HTML em Base64 que, decodificado, contém termos como "expiram hoje", "resgatar agora" e "pontos".
5. **Caça retroativa:** procurar nos logs de e-mail os padrões acima nos últimos 90 dias e cruzar com os acessos ao proxy, para identificar quem clicou.

### Para a gestão de riscos e a marca

- Manter **DMARC com `p=reject`** em todos os domínios da instituição, inclusive os que não enviam e-mail.
- Ter processo de **takedown** de domínios e páginas falsas com tempo de resposta definido, já que a página vive poucos dias.
- Reforçar a mensagem que as próprias instituições já usam: banco e programa de pontos não enviam link de resgate por e-mail, SMS ou WhatsApp.

### Para conscientização

- Usar este golpe como exemplo real nos treinamentos, mostrando os três sinais: urgência ("vence hoje"), valor alto de pontos e link para domínio que não é do banco.

---

## IOCs

**Validade:** baixa. A amostra é de 2023 e a infraestrutura provavelmente já foi desativada. Use para **caça retroativa**, não como bloqueio preventivo.

| Tipo | Indicador | Uso recomendado |
|---|---|---|
| Domínio | `blog1seguimentmydomaine2bra[.]me` | Caça em logs de DNS e proxy |
| URL | `hxxps://blog1seguimentmydomaine2bra[.]me/` | Caça em logs de proxy |
| IPv4 | `137[.]184[.]34[.]4` | Caça em logs de e-mail (IP de VPS pode ter sido reatribuído) |
| Remetente | `banco.bradesco@atendimento[.]com[.]br` | Caça em logs de e-mail |
| Hostname | `ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` | Padrão para a regra 3 |

---

## Lacunas e próximos passos

Este relatório se apoia em **uma única amostra** de e-mail, o que limita a confiança sobre o tamanho e a organização da campanha. Para elevar a confiança, os próximos passos seriam:

- consultar o histórico de registro do domínio (WHOIS) e o DNS passivo, para encontrar outros domínios ligados à mesma infraestrutura;
- reunir novas amostras do mesmo tema e comparar padrões de servidor, domínio e texto;
- analisar a página de destino, se uma nova onda estiver ativa, para confirmar quais dados são coletados.

---

*Relatório elaborado a partir de amostra real recebida e de fontes abertas. Indicadores com defang para evitar cliques acidentais.*
