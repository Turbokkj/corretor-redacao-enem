# Corretor de Redação do Enem

Skill para o Claude que corrige redações do Enem como um avaliador oficial. Ela usa os critérios da **Cartilha do Participante 2026 (Inep/MEC)**: 5 competências, de 0 a 200 pontos cada, com total de até 1000.

Você envia a redação e o tema da proposta. A skill devolve a nota de cada competência, os desvios com a correção, o que falta para subir de nível e uma reescrita de exemplo.

## O que a skill faz

- **Triagem de anulação:** verifica fuga ao tema, texto insuficiente, cópia dos motivadores, identificação fora do lugar e outras causas de nota zero.
- **Nota por competência (C1 a C5):** cada uma com um nível (0, 40, 80, 120, 160 ou 200), justificado com trechos do próprio texto.
- **Desvios linguísticos:** mostra o trecho original, a versão corrigida e o tipo de desvio.
- **Plano de melhoria:** o que fazer para subir de nível em cada competência e os três passos de maior impacto.
- **Comparação entre versões:** se você reenviar o texto revisado, mostra o que mudou em cada nota.

## Como usar

1. Instale a skill: no Claude, abra o arquivo `corretor-redacao-enem.skill` e clique em **Salvar skill**. Ou copie a pasta `corretor-redacao-enem/` para o seu ambiente de skills.
2. Em um novo chat, envie a redação (texto, foto ou PDF) e o tema da proposta.
3. Peça a correção, por exemplo: "corrige minha redação" ou "quanto eu tiraria?".

Sem o tema, a skill ainda corrige, mas a C2 fica provisória, porque a avaliação de tangenciamento depende do recorte exato da frase temática.

## Estrutura do repositório

```
corretor-redacao-enem/
├── SKILL.md                          # Fluxo de correção e formato da resposta
├── README.md                         # Este arquivo
└── references/
    ├── competencias.md               # Descritores dos níveis e critérios de C1 a C5
    └── anulacao-e-penalidades.md     # Nota zero, tangenciamento, discrepância e direitos humanos
```

## Fontes e limites

- Os descritores de nível e os critérios de cada competência vêm da cartilha oficial.
- As faixas de contagem ("como usar na prática") são **heurísticas de calibragem** criadas para dar consistência à correção. Não são critérios oficiais do Inep.
- A nota gerada é uma **estimativa**. Na prova real, dois avaliadores corrigem de forma independente, a nota final é a média e a variação entre corretores é comum.
- A skill não substitui um professor nem a correção oficial.

## Licença

Defina a licença antes de publicar (por exemplo, MIT). A cartilha do Inep pode ser reproduzida citando a fonte, conforme o próprio documento.
