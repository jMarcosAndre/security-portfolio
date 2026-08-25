# Caso 01 — Phishing "Amazon Security Update" via Site WordPress Comprometido

**Data da investigação:** Fri, 2 Jan 2015 21:18:53
**Fonte:** Dataset Kaggle — Phishing Email Dataset (Nazario)
**Classificação final:** Phishing confirmado

## Contexto

E-mail com assunto "Important Security Update", alegando ser enviado pela "Amazon.com". O remetente real, porém, é `125117@ihp-osb-lngweb5.ihp.iinet.net.au` — um domínio de um provedor de internet australiano (iiNet), sem nenhuma relação com a Amazon. O campo Reply-To aponta para `amazon@croydonpodiatrygroup.com.au`, o domínio de uma clínica de podiatria australiana. O e-mail solicita que o destinatário clique em um link para "atualizar sua conta", alegando que ela foi recentemente comprometida.

## Investigação

**Indicadores críticos:**
- **DKIM Failed** — `dkim=none reason="no signature"`, `dkim-adsp=none (insecure policy)`.
- **DMARC ausente** — `dmarc=none header.from=croydonpodiatrygroup.com.au`.
- **Domínio do remetente não corresponde ao esperado** — o e-mail alega ser da Amazon, mas a origem técnica (`ihp-osb-lngweb5.ihp.iinet.net.au`, IP de origem `202.59.111.225`) e o Reply-To (`croydonpodiatrygroup.com.au`) não têm nenhuma relação com o domínio oficial da Amazon.
- **Evidência de site legítimo comprometido** — o campo `X-PHP-Script: croydonpodiatrygroup.com.au/wp-admin/hatty.php` indica que o e-mail foi disparado a partir do painel administrativo (wp-admin) de um site WordPress comprometido, usado como infraestrutura de envio pelo atacante.
- **Sem anexo** — o vetor de ataque é exclusivamente o link malicioso embutido no corpo, não um arquivo.
- **Escaneado por Sophos (via IronPort)**, sem flag de detecção no momento da análise — reforça que a ameaça não depende de payload binário, e sim de engenharia social.

**Indicadores de engenharia social:**
- **Gatilho de urgência** — "your amazon account has been recently compromised", induzindo ação imediata.
- **Link com destino diferente do texto exibido** — "Click Here" oculta a URL real de destino.
- **Tom de autoridade** — o e-mail se apresenta como comunicação oficial da Amazon, explorando a confiança na marca.
- **Saudação genérica** — "Dear Customer", sem personalização, típico de campanha em massa.
- **Erro gramatical** — pontuação duplicada ("compromised.." — dois pontos finais), inconsistente com comunicação oficial corporativa.

## Conclusão

Classificação: **Phishing confirmado**.

A combinação de falha de autenticação (DKIM/DMARC ausentes), incompatibilidade entre o domínio alegado (Amazon) e a infraestrutura real de envio (site comprometido de terceiro), somada aos indicadores clássicos de engenharia social (urgência, link mascarado, saudação genérica), configura evidência suficiente para classificação como phishing, sem necessidade de análise adicional de anexo.

## O que aprendi

A importância de correlacionar o campo `X-PHP-Script` como evidência de que o e-mail não partiu de um servidor de e-mail legítimo, mas de um **site WordPress comprometido** sendo abusado como infraestrutura de disparo, um padrão comum em campanhas de phishing de baixo custo, onde o atacante não precisa manter servidor próprio, apenas explorar sites vulneráveis de terceiros inocentes.