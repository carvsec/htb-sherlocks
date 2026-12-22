# Brutus: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** DFIR
- **Tema:** Brute force SSH e persistência em Linux
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Servidor Confluence foi acessado por brute force SSH e, depois do acesso, o atacante fez ações adicionais no servidor. A investigação usa auth.log e wtmp para reconstruir acesso, escalação, persistência e conexões.

## O que eu investiguei

IP do brute force, conta acessada, horário UTC do login manual no wtmp, número da sessão SSH, usuário novo criado com privilégio maior e técnica MITRE de persistência por criação de conta.

## Evidências e achados principais

Conta root acessada após brute force; sessão SSH identificada; usuário novo com privilégio criado como persistência; técnica de criação de conta registrada nas tasks.

## Ferramentas

Logs auth.log e wtmp indicados no cenário. Ferramenta de análise não visível no print.

## Conclusão

O caso mostra a cadeia completa de um brute force bem-sucedido até a persistência, e o valor de correlacionar auth.log com wtmp para separar tentativa, login e sessão.
