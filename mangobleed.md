# MangoBleed: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** DFIR
- **Tema:** Exploração de vulnerabilidade MongoDB e acesso remoto
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Incidente de alta prioridade em servidor MongoDB secundário mantido uma vez por mês, com vulnerabilidade conhecida chamada MangoBleed. Foi coletada imagem de triagem com UAC e acesso root para análise rápida.

## O que eu investiguei

CVE da vulnerabilidade MongoDB, versão instalada, IP remoto do atacante nos logs, início da exploração, total de conexões maliciosas e horário do acesso remoto após brute force.

## Evidências e achados principais

Exploração confirmada nos logs do MongoDB; milhares de conexões maliciosas; informações de sessão vazadas permitiram acesso remoto posterior.

## Ferramentas

Logs do MongoDB e coleta com UAC indicados no cenário. Ferramenta de análise não visível no print.

## Conclusão

O caso liga exploração de serviço exposto, vazamento de sessão e acesso remoto, mostrando por que patch e segmentação de banco importam.
