# song-highlights

Conteúdo de estudos da pós-graduação em **Engenharia de Software com IA Aplicada**, da **UniPDS**.

Disciplina: **APIs de IA Generativa e Prompt Engineering**. Este repositório é o projeto do **módulo 4** — memória, preferências e compactação de contexto. O ponto de partida é o template da aula; o que está aqui é o exercício dessa unidade.

Recomendador de músicas que conversa, guarda o que o usuário gosta e compacta o histórico para a conversa não crescer sem limite. O usuário fala em linguagem natural. O grafo responde, extrai preferências em JSON e, quando a conversa passa de um tamanho, resume o que importa e apaga as mensagens antigas do contexto ativo.

## O que este módulo acrescenta

As unidades anteriores já cobriam OpenRouter, saída estruturada, LangGraph, rotas condicionais e testes. O que entra agora é tratar memória como parte do sistema, em vez de reenviar a conversa inteira a cada chamada.

- **Duas memórias, dois bancos.** O Postgres guarda o histórico da thread e os checkpoints do LangGraph, para a conversa continuar depois que o processo reinicia. O SQLite guarda só o que serve de contexto: preferências estáveis e o resumo. O detalhado fica num lugar; o enxuto, no outro.
- **Preferência não é o histórico.** Nome, idade, gêneros e bandas são extraídos da fala, mesclados com o que já existia (`mergePreferences`) e injetados de volta no prompt como um bloco pequeno. Um usuário pode ter várias threads e ainda assim carregar o mesmo perfil.
- **Contexto tem teto.** A partir de `maxMessagesToSummary` mensagens (hoje 6), o `chat` marca `needsSummarization`. O nó `summarize` gera um resumo incremental — o resumo anterior mais as mensagens novas — e remove do estado tudo menos as duas mensagens mais recentes. O essencial continua no `conversationSummary`; o modelo deixa de pagar o histórico bruto a cada turno.

```
START → chat
          ├─ há preferências novas → savePreferences → (summarize | END)
          ├─ histórico passou do limite → summarize → END
          └─ senão → END
```

## Como rodar

Node.js `>= 24.10`. Copie `.env.example` para `.env` e preencha `OPENROUTER_API_KEY`.

```bash
npm install
npm run docker:up
npm run chat:erickwendel    # CLI; também existe chat:ana
npm run langgraph:serve     # Studio / chat do grafo
npm test
```

O Postgres local sobe com usuário `postgres`, senha `mysecretpassword`, banco `song_recommender`, porta `5432`. As preferências ficam em `preferences.db` (SQLite), na pasta do projeto.

Se a extensão do editor recusar a senha e o log do container não mostrar nenhuma tentativa, outro Postgres da máquina já está escutando a porta `5432`. A conexão está caindo nesse serviço, não no container.

## O que isto não é

Não é um catálogo de músicas nem um produto de recomendação. O modelo sugere a partir do que lembra da conversa; não há busca em um acervo. Modelos `:free` do OpenRouter têm cota diária da conta.

## Licença

MIT (template original da disciplina).
