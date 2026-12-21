# Vamos Aprender

Jogo educativo para praticar **inglês** e **italiano** em sessões de 10 minutos.

## Funcionalidades

- Seleção entre inglês e italiano.
- Três módulos: vocabulário, gramática e frases contextualizadas.
- Progressão automática de dificuldade de A1 a C1.
- Pontuação por tentativas e cronômetro de 10 minutos.
- Bancos de exercícios independentes em arquivos JSON.
- Conteúdo A1–B1 voltado a fundamentos e situações cotidianas; B2–C1 com temas adultos, acadêmicos e análise crítica.

## Estrutura do projeto

```text
index.html
README.md
data/
  english/
    vocabulary.json
    grammar.json
    sentences.json
  italian/
    vocabulary.json
    grammar.json
    sentences.json
```

Cada arquivo JSON contém um objeto com `language`, `module` e uma lista `questions`. O jogo carrega os três módulos do idioma escolhido sob demanda.

## Conteúdo atual

| Idioma | Vocabulário | Gramática | Frases | Total |
|---|---:|---:|---:|---:|
| Inglês | 119 | 107 | 102 | 328 |
| Italiano | 119 | 107 | 102 | 328 |
| **Total** | **238** | **214** | **204** | **656** |

Após o primeiro lote de expansão, cada idioma possui 16 questões A1, 16 A2, 16 B1, 18 B2 e 18 C1 em vocabulário; e 12 questões A1, 12 A2, 12 B1, 18 B2 e 18 C1 em gramática e frases. A expansão até 1.000 questões por idioma será feita em lotes, com revisão de conteúdo e equilíbrio entre níveis e módulos.

## Publicação no GitHub Pages

O projeto é um site estático. Para publicar:
1. Abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/(root)`.
4. Salve. O site ficará disponível em `https://dmarchi3.github.io/vamos-aprender/` após o deploy.

## Próximas evoluções

- Ampliar a base de exercícios por nível CEFR.
- Acrescentar explicações e exemplos contextualizados.
- Revisão de erros e repetição espaçada.
- Melhorias de acessibilidade e acompanhamento de progresso.

## Licença

O código e os conteúdos ainda não receberam uma licença de reutilização. Até que uma licença seja escolhida, não se deve presumir autorização para redistribuição ou uso comercial.
