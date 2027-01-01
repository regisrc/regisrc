![Filipe Eduardo Regis · Software Engineer](./header.svg)

[LinkedIn](https://www.linkedin.com/in/filipeeduardoregis/) · [Ler em português](https://github.com/regisrc)

I'm a software engineer at **Mercado Livre**, based in Blumenau, Brazil. I work with **C#/.NET, Java, Kotlin and Go**. I've also worked as a tech lead at Ambev Tech and built full-stack applications with React.

I like exploring what happens between a request and a response. When is an HTTP call worth retrying? When someone changes their vote, how do you update a poll that's open in several browsers?

## Selected projects

**[HTTP integrations with RestSharp and Polly](https://github.com/regisrc/RestSharpWithPollyExample)** · C# and .NET<br>
I separated request construction from the policy that decides which responses warrant a retry, how often to retry and how long to wait. The [tests](https://github.com/regisrc/RestSharpWithPollyExample/blob/master/Tests/Services/ExampleServiceTest.cs) simulate HTTP responses without calling an external API.

**[Chat room with a stock quote bot](https://github.com/regisrc/jobsity-csharp-challenge)** · .NET, React and RabbitMQ<br>
When someone types a command like `/stock=aapl.us`, the [bot](https://github.com/regisrc/jobsity-csharp-challenge/blob/master/ChatBot/Application/Service/MessageService.cs) calls an API, reads the opening price from a CSV file and posts the result back to the same room.

**[Real-time polls](https://github.com/regisrc/nlw-expert-nodejs)** · TypeScript, Fastify, PostgreSQL and Redis<br>
In this NLW Expert project, [changing a vote](https://github.com/regisrc/nlw-expert-nodejs/blob/master/src/http/routes/vote-on-poll.ts) subtracts one from the previous option and adds one to the new choice. Subscribers receive both updates over WebSocket.

**[C# namespace converter](https://github.com/regisrc/OldToNewFileScopedNamespace)** · JavaScript<br>
I built a browser tool that converts block-scoped namespaces to the file-scoped syntax introduced in C# 10. [Try it with the built-in example](https://regisrc.github.io/OldToNewFileScopedNamespace/).
