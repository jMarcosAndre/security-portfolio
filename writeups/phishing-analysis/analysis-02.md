# Caso 02 — Phishing "Security Alert" com Falsa Precisão Geográfica

**Data da investigação:** [28/08/2026]
**Fonte:** Dataset Kaggle — Phishing Email Dataset
**Classificação final:** Phishing confirmado

## Contexto

E-mail com assunto "someone has your password", alegando vir de um "Email Administrator" (remetente: `security_update@webmail[.]com`). Informa que a conta do destinatário foi acessada de Kuala Lumpur, Malásia, a partir do IP `115[.]254[.]224[.]100`, solicitando troca imediata de senha através do link "Change Password".

## Investigação

**Indicadores identificados:**

- Domínio do remetente (`webmail[.]com`) incompatível com uma comunicação oficial de segurança — provedor de e-mail genérico, não institucional.
- Gatilho de urgência: menção a risco de "conta sequestrada" (hijacked).
- Uso de falsa precisão geográfica (cidade + IP específicos) para aumentar a credibilidade do alarme, técnica mais sofisticada que um alerta genérico.
- Link de ação ("Change Password") sem exibição da URL de destino real.
- Cláusula de não resposta ("replies... can not be delivered"), impedindo verificação direta pela vítima.

**Achado operacional relevante:** a lista de destinatários da campanha (centenas de endereços de e-mail) apareceu **visível no corpo da mensagem**, em vez de oculta via BCC — indicando falha operacional do atacante e confirmando se tratar de uma campanha de disparo em massa, não um ataque direcionado (spear phishing).

## Conclusão

Classificação: **Phishing confirmado**.

A combinação de domínio de remetente não institucional, gatilho de urgência com falsa precisão geográfica, e ocultação da URL de destino real é suficiente para classificar como tentativa de phishing, mesmo sem headers de autenticação (SPF/DKIM) disponíveis nesta amostra.

## O que aprendi

Diferente do Caso 01 (que usava personificação direta de marca conhecida), esta campanha usa uma tática distinta: simular um alerta de segurança genérico com dados "específicos" (localização, IP) para parecer mais verossímil. Também reforcei que falhas operacionais do próprio atacante (como exposição da lista de destinatários) podem ser, por si só, um indicador de mass phishing.


