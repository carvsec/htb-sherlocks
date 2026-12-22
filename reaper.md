# Reaper: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** DFIR
- **Tema:** Captura de rede, logs de eventos e interceptação de credenciais
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Alerta de SIEM sobre evento suspeito de login. O IP não era reconhecido e a usuária nunca usou VPN. Foram fornecidos captura de rede e logs de eventos do período para correlacionar evidências.

## O que eu investiguei

IPs dos hosts, conta com hash roubado, IP do controlador usado para interceptar credenciais, hostname, porta do workstation comprometido e logon ID.

## Evidências e achados principais

Credencial interceptada em rede; conta vítima identificada; correlação entre captura e logs de eventos confirmou o login suspeito.

## Ferramentas

Wireshark, que eu usei para análise de tráfego PCAP. Captura de rede e logs de eventos indicados no cenário.

## Conclusão

Correlacionar PCAP com log de evento transforma alerta solto de SIEM em incidente confirmado com vítima e origem.
