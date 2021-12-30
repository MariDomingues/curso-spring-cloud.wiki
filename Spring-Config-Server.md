* O **Eureka Client** é usado não apenas para se registrar no **Eureka Server**, mas também para buscar as outras instâncias que já se registraram. O **Ribbon** utiliza essas informações para aplicar o seu algoritmo de Load Balancing no momento em que o `RestTemplate` efetua as suas requisições para uma outra aplicação.
    * Como explicado, temos três tecnologias principais nesse cenário de Load Balancing: O `RestTemplate`, que usamos para fazer uma requisição a uma aplicação, através do seu nome, o **Eureka Client**, que fornece as instâncias disponíveis de um determinado serviço, e o Ribbon que, através da anotação `@LoadBalanced`, aprimora o `RestTemplate` com o processo de Load Balancing.

* Um servidor de configuração é o lugar central para definir as configurações dos serviços
* Todas as configurações dos microsserviços devem ficar **externalizadas** e **centralizadas**
* O **Spring Config Server** é uma implementação do servidor do projeto **Spring Cloud**
* Sobre a integração dos microsserviços com o servidor de configuração
    * Para tal, devemos configurar o **nome do microsserviço**, **profile** e **URL do Config Server**
* Existem várias formas de definir um repositório de configurações, entre elas o GitHub