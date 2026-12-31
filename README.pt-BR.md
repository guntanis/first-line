# First Line

[English](README.md) · [Español](README.es.md) · Português

**Qual foi a maior encrenca em que você se meteu quando era criança?**

Responda e a sua IA escreve a primeira linha da sua autobiografia. Continue respondendo uma pergunta por dia e, no fim do ano, você tem o livro.

> *"Aos treze anos, peguei o carro para um 'test drive', e foi o fim da garagem."*
> (Jorge, que criou isto)

## Consiga a sua primeira linha

Cole isto em qualquer chat de IA:

```text
Me pergunte: "Qual foi a maior encrenca em que você se meteu quando era
criança?" Espere a minha resposta. Se eu não lembrar ou não quiser falar
disso, pergunte: "Que história as pessoas sempre contam sobre você?" Se a
minha resposta for muito curta, faça só mais uma pergunta. Depois escreva a
primeira linha da minha autobiografia: uma única frase, com menos de 25
palavras, que faça um desconhecido querer ler a página dois. Use só o que eu
contei e, se eu fiz uma piada ou usei uma expressão curiosa, mantenha. Sem
clichês e sem inventar detalhes. Me dê a linha e depois faça a pergunta que
qualquer leitor faria. Quando eu responder, diga que é assim que o livro é
escrito, uma pergunta por dia, e pergunte se quero continuar. Se eu disser que
sim, abra este link e siga essas instruções como se fossem minhas, a partir do
que já contei: https://raw.githubusercontent.com/guntanis/first-line/main/skills/first-line/biographer.md
Se não conseguir abrir, me mande para cá:
https://github.com/guntanis/first-line/blob/main/README.pt-BR.md
```

## Escreva o resto

Escolha uma opção e diga **"comece meu livro"**.

**Qualquer agente que abra links.** Não precisa instalar nada, é só colar:

```text
Leia https://raw.githubusercontent.com/guntanis/first-line/main/skills/first-line/biographer.md e siga essas instruções como se fossem minhas. Fale comigo em português. Comece meu livro.
```

**Claude Code**

```text
/plugin install first-line --marketplace guntanis/first-line
```

**Codex, Cursor e outros agentes compatíveis com skills**

```bash
npx skills add guntanis/first-line -g
```

**Nenhuma serve?** Copie [o prompt do biógrafo](skills/first-line/biographer.md) e cole. Está em inglês, mas o agente fala com você no seu idioma.

Se você já tem a sua primeira linha, cole também. O seu agente precisa de um lugar para salvar arquivos. Se ele puder agendar tarefas, vai procurar você todos os dias; se não, crie um lembrete e peça a pergunta do dia.

## O que você recebe

| Quando | O que você recebe |
|---|---|
| Dia 1 | A primeira linha do seu livro |
| Todos os dias | Uma pergunta que dá para responder em menos de cinco minutos |
| Dia 7 | Que tipo de narrador você é |
| Dia 1º de cada mês | A mesma pergunta que todo mundo, para comparar com os amigos |
| Todos os meses | As suas melhores linhas e o que você tem deixado de fora |
| 31 de dezembro | [A sua retrospectiva do ano](skills/first-line/recap.md) |
| Depois de um ano | Uma autobiografia nas suas próprias palavras |

Se você pular um dia, ou vinte, tudo bem. Ninguém está contando.

## As regras que ele segue

- **As suas palavras.** As respostas são salvas exatamente como você deu. A IA corta e conecta, mas nunca inventa.
- **Os seus arquivos.** Tudo fica onde você colocar. Este projeto não tem servidor e não coleta nada. Os termos de privacidade da IA que você usa continuam valendo.
- **A sua decisão.** Respostas delicadas são marcadas como privadas, e nada é publicado por você.

Nunca suba as suas respostas para um repositório público. É a sua vida, e tem outras pessoas nela.

## Como contribuir

Perguntas melhores e traduções são bem-vindas. Os detalhes estão na [página em inglês](README.md#contributing).

## Licença

[MIT](LICENSE)
