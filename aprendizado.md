# Agentes de inteligência artificial no controle de versões

Atividade 1.4 da disciplina de Governo Digital (Mestrado, IDP).

## O que é um agente de IA neste contexto

Um agente de inteligência artificial recebe um objetivo em linguagem natural, planeja as etapas necessárias e executa comandos em ferramentas reais, como o Git e o GitHub CLI (`gh`). Ele observa o resultado de cada comando antes de decidir o passo seguinte.

## Como o agente pode ajudar

- Criar e clonar repositórios, branches e commits.
- Redigir mensagens de commit e descrições de Pull Requests.
- Conferir o estado do repositório e apontar erros.
- Explicar a finalidade de cada comando, apoiando o aprendizado.

## Cuidados necessários

- **Supervisão humana:** ações públicas ou difíceis de reverter, como criar um repositório público ou realizar um merge, devem depender de autorização.
- **Proteção de credenciais:** tokens e senhas não devem aparecer em arquivos, commits ou mensagens.
- **Revisão do conteúdo:** o agente pode errar, e a responsabilidade pelo resultado continua sendo da pessoa que o utiliza.

## Relação com o Governo Digital

O controle de versões registra quem alterou o quê, quando e com qual justificativa. No setor público, esse histórico favorece a transparência e a auditoria. O uso de agentes pode agilizar o trabalho, desde que a rastreabilidade e a decisão humana sejam preservadas.

## Fluxo praticado nesta atividade

1. Criação do repositório público e clonagem.
2. Criação da branch `atividade-1-4`.
3. Commit deste arquivo e envio da branch ao GitHub.
4. Abertura de um Pull Request para revisão.
5. Merge na branch `main` somente após autorização humana.
