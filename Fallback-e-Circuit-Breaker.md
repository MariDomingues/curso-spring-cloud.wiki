* O impacto na aplicação por problemas de lentidão ao consultar outros microsserviços
* Como funciona o **Circuit Breaker**
* Os problemas gerados na integração da Loja com o Fornecedor
* A implementação do Circuit Breaker com Resilience4j, limitando o tempo de processamento para 5 segundos em exponencial, com o máximo de 10 tentativas
* Como funciona o **Fallback Method**
* O uso do **Fallback** para tratar a interrupção da Thread efetuada pelo **Circuit Breaker**
* Seguindo o exemplo de: [resilience4j example](https://reflectoring.io/retry-with-springboot-resilience4j/#using-the-spring-boot-resilience4j-retry-module)