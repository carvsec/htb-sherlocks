# SmartyPants: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** DFIR
- **Tema:** Ransomware, coleta de documentos e exfiltração em nuvem
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Usuário importante de sistema Windows corporativo teve arquivos roubados e depois deletados, com pedido de resgate. Logs de debug do SmartScreen habilitados dias antes ajudam a triagem rápida.

## O que eu investiguei

Horário do login RDP do atacante, primeira ferramenta baixada, Everything portátil executado, documentos confidenciais acessados e utilitário de nuvem para exfiltrar.

## Evidências e achados principais

Acesso RDP identificado; Everything usado para localizar documentos confidenciais; utilitário de nuvem instalado para roubo e exfiltração.

## Ferramentas

Logs de debug indicados no cenário; Everything e utilitário de nuvem aparecem nas tasks. Ferramenta de análise não visível no print.

## Conclusão

Antes de criptografar ou deletar, o atacante coletou e exfiltrou, padrão de dupla extorsão que a triagem precisa confirmar rápido.
