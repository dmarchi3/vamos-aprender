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
| Inglês | 54 | 42 | 42 | 138 |
| Italiano | 54 | 42 | 42 | 138 |
| **Total** | **108** | **84** | **84** | **276** |

Os bancos de cada idioma possuem 12 questões B2 e 12 questões C1 em cada módulo. Os demais níveis foram preservados.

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
