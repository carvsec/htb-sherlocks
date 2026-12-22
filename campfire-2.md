# Campfire-2: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** Não visível no print
- **Tema:** AS-REP Roasting em controlador de domínio
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Rede sob ataque, alerta de conta solicitando ticket TGT de controlador de domínio. A conta não era usada há tempos e o caso envolve AS-REP Roasting em conta com pré-autenticação desabilitada.

## O que eu investiguei

Horário do ataque AS-REP Roasting e pedido de Kerberos, usuário alvo, SID da conta, IP interno do host comprometido e conta usada para o ataque.

## Evidências e achados principais

Conta alvo e SID identificados; host interno comprometido localizado; ataque Kerberos confirmado nos logs de segurança do DC.

## Ferramentas

Logs de segurança do controlador de domínio indicados nas tasks. Ferramenta de análise não visível no print.

## Conclusão

Conta sem pré-autenticação Kerberos vira alvo fácil de roasting, e o log do DC entrega origem e vítima.
