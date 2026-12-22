# SSHole: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** DFIR
- **Tema:** Tráfego suspeito e exploração em jumpbox
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Tráfego suspeito foi observado a partir de um jumpbox mal configurado em um domínio suspeito. A evidência foi coletada do servidor jumpbox para determinar como o atacante entrou e o que fez depois.

## O que eu investiguei

Distribuição e versão do servidor alvo, CVE explorada, horário da exploração, conta abusada, string de bypass de autenticação e comandos posteriores.

## Evidências e achados principais

Servidor alvo identificado; vulnerabilidade explorada com CVE registrada; conta abusada e bypass de autenticação identificados nas tasks.

## Ferramentas

Wireshark, que eu usei para labs de análise de tráfego. Evidência do jumpbox indicada no cenário.

## Conclusão

O lab conecta exposição de serviço, exploração de vulnerabilidade conhecida e abuso de conta, um padrão clássico de acesso inicial.
