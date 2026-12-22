# Baggage: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** DFIR
- **Tema:** Artefatos ShellBags e acesso a dados sensíveis
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Análise de artefatos ShellBags para encontrar evidência de acesso a pastas por um usuário específico, acesso a compartilhamentos de rede e navegação em conteúdo de arquivos, indicando coleta, staging e exfiltração potencial.

## O que eu investiguei

Arquivo baixado pela conta comprometida, utilitário de busca de dados sensíveis, horário de acesso à pasta VPN, diretório de senhas, compartilhamento de rede acessado, país de destino e arquivo no compartilhamento.

## Evidências e achados principais

Everything usado para buscar dados sensíveis; pasta de senhas e compartilhamento de rede acessados; arquivo de planos acessado no compartilhamento.

## Ferramentas

ShellBags Explorer e Timeline Explorer, confirmados por mim para forense Windows e artefatos de sistema de arquivos. Artefatos ShellBags indicados no cenário.

## Conclusão

ShellBags provam navegação e acesso mesmo sem o arquivo presente, evidência útil para confirmar coleta e staging em investigação de exfiltração.
