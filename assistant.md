# Assistant: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** DFIR
- **Tema:** Acesso remoto não autorizado e coleta de dados em Windows
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Credenciais de um engenheiro de QA vazaram e o PC Windows 11 dele foi acessado remotamente sem autorização. A evidência são logs PCA do host comprometido, para montar a linha do tempo.

## O que eu investiguei

Caminho do setup baixado pelo acesso RDP não autorizado, horário de instalação do utilitário, ferramenta de coleta baixada, processo morto pelo atacante, início da coleta e tempo até a exfiltração potencial.

## Evidências e achados principais

Utilitário remoto instalado após falha inicial; ferramenta de coleta baixada; processo encerrado pelo atacante ao perceber erro de conexão; coleta iniciada poucos minutos depois, com janela curta até a exfiltração potencial.

## Ferramentas

Logs PCA indicados no cenário. Ferramenta de análise não visível no print.

## Conclusão

A linha do tempo curta entre acesso, instalação e coleta reforça a importância de detectar acesso remoto anômalo antes da fase de exfiltração.
