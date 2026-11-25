# Falhas e correções

| data | o que quebrou | menor correçêo | prompt ou infra |
|---|---|---|---|
| 2026-09-26 | Texto do atributo `data-def` foi traduzido junto com o conteúdo visível | Manter atributos da tag idênticos à origem e traduzir só o texto entre tags | prompt |
| 2026-09-26 | Traduçêo parcial nêo pôde ser serializada porque a gravaçêo exigia chaves das partes anteriores | Mesclar o segmento novo ao JSON já existente antes de ordenar e gravar | prompt |
| 2026-09-25 | Captura da aula 12 aconteceu antes de terminar a cópia das imagens | Esperar materializaçêo de todos os assets antes das capturas e recapturar a aula | infra |
| 2026-09-25 | Critérios rejeitavam desenho e legenda afirmava luz inexistente | Alinhar conclusêo ao método permitido e distinguir proposta de observaçêo | prompt |
