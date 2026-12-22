# Agentic Duke

Demo code for my AI talks using the [Jakarta Agentic AI Specification](https://jakarta.ee/specifications/agentic/).

The application runs on [GlassFish](https://glassfish.org) 9 with [Eclipse Conatia](https://github.com/eclipse-ee4j/conatia)
as the Jakarta Agentic AI implementation. Conatia is not published to a Maven repository yet, so build and install it locally first:

```
git clone https://github.com/eclipse-ee4j/conatia.git
cd conatia && mvn install
```

Export an environment variable named ANTHROPIC_API_KEY with your Anthropic API Key for these examples to work.

```
export ANTHROPIC_API_KEY=<INSERT KEY HERE>
```

Compile and run the application

```
mvn clean package -Prun
```

The `run` profile unpacks GlassFish into `target/glassfish9`, installs Conatia and the Jakarta Agentic AI API into it,
deploys the application through the autodeploy directory and starts the server in the foreground. Stop it with Ctrl+C.

Test the endpoint (using https://httpie.io)
```
http :8080/agentic-duke/ai message=='Tell me about white peking ducks'
```
