# Vamos Aprender

Jogo educativo para praticar **inglês** e **italiano** em sessões de 10 minutos.

## Funcionalidades

- Seleção entre inglês e italiano.
- Três módulos: vocabulário, gramática e frases contextualizadas.
- Progressão automática de dificuldade de A1 a C1.
- Pontuação por tentativas e cronômetro de 10 minutos.
- Bancos de exercícios independentes em arquivos JSON.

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
| Inglês | 38 | 26 | 26 | 90 |
| Italiano | 38 | 26 | 26 | 90 |
| **Total** | **76** | **52** | **52** | **180** |

## Publicação no GitHub Pages

O projeto é um site estático. Para publicar:
1. Abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/(root)`.
4. Salve. O site ficará disponível em `https://dmarchi3.github.io/vamos-aprender/` após o deploy.

## Próximas evoluções

- Ampliar a base de vocabulário, gramática e frases por nível CEFR.
- Acrescentar explicações e exemplos contextualizados.
- Revisão de erros e repetição espaçada.
- Melhorias de acessibilidade e acompanhamento de progresso.

## Licença

O código e os conteúdos ainda não receberam uma licença de reutilização. Até que uma licença seja escolhida, não se deve presumir autorização para redistribuição ou uso comercial.
