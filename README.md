![Filipe Eduardo Regis · Software Engineer](./header.svg)

[LinkedIn](https://www.linkedin.com/in/filipeeduardoregis/) · [Read in English](https://github.com/regisrc/regisrc/blob/main/README.en.md)

Sou engenheiro de software no **Mercado Livre** e moro em Blumenau, SC. Trabalho com **C#/.NET, Java, Kotlin e Go**. Minha experiência inclui liderança técnica na Ambev Tech e desenvolvimento full stack com React.

Gosto de investigar o que acontece entre uma requisição e a resposta. Quando vale a pena repetir uma chamada HTTP? Como atualizar uma enquete aberta em vários navegadores quando alguém muda de voto?

## Projetos em destaque

**[Integrações HTTP com RestSharp e Polly](https://github.com/regisrc/RestSharpWithPollyExample)** · C# e .NET<br>
Separei a montagem da requisição das regras que definem quando repetir a chamada, quantas vezes tentar e quanto esperar. Os [testes com respostas simuladas](https://github.com/regisrc/RestSharpWithPollyExample/blob/master/Tests/Services/ExampleServiceTest.cs) dispensam uma API externa.

**[Chat com bot de cotações](https://github.com/regisrc/jobsity-csharp-challenge)** · .NET, React e RabbitMQ<br>
Ao receber um comando como `/stock=aapl.us`, o [bot](https://github.com/regisrc/jobsity-csharp-challenge/blob/master/ChatBot/Application/Service/MessageService.cs) consulta uma API, lê o preço de abertura em um arquivo CSV e publica a resposta na sala de origem.

**[Enquetes em tempo real](https://github.com/regisrc/nlw-expert-nodejs)** · TypeScript, Fastify, PostgreSQL e Redis<br>
Neste projeto da NLW Expert, a [troca de voto](https://github.com/regisrc/nlw-expert-nodejs/blob/master/src/http/routes/vote-on-poll.ts) reduz a contagem da opção anterior e soma um voto à nova. Quem acompanha a enquete recebe as duas atualizações por WebSocket.

**[Conversor de namespaces em C#](https://github.com/regisrc/OldToNewFileScopedNamespace)** · JavaScript<br>
Criei uma ferramenta para converter declarações de namespace com chaves para a sintaxe `namespace Nome;` do C# 10. [Experimente no navegador](https://regisrc.github.io/OldToNewFileScopedNamespace/) com o exemplo incluído.
