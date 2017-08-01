# O que contém este pacote?

Pacote escrito utilizando alguns recursos externos como:
> [illuminate/http](https://packagist.org/packages/illuminate/http) desenvolvido por *Taylor Otwell* o grande gênio por trás do **Laravel** utilizando o poderoso pacote `HttpFoundation` do Symfony enfim...

> [league/container](https://packagist.org/packages/league/container) desenvolvido pela "A liga do php" tem o papel essencial em nossa aplicação.

Esse pacote [illuminate/http](https://packagist.org/packages/illuminate/http) abstrai todo o escopo da requisição, um exemplo de caso de uso seria as famosas `queryString`, `form_params` e etc.

Como toda rota necessita de um tratamento especial, esse pacote assim como o Laravel e tantos outros, injeta automaticamente as classes que compõe o pacote; exemplo: `Illuminate\Http\Request` e `Illuminate\Http\Response`.

-Illuminate\Http\Request -> trabalha com a requisição atual
-Illuminate\Http\Response -> trabalha a resposta para o "usuário"

Você é livre para registrar classes no *recipiente* de serviços, ensinaremos em tópicos futuros como fazê-lo!

# Recomendação

Recomendo que utilize este recurso apenas para pequenas e média aplicações, tanto que não fiz a inserção de registro de `grupos` e `resources` para não dar uma grande carga ao pacote, a ideia é que este pacote sirva para 
casos simples de implementação.

Para usufruir de grandes recursos, é recomendado utilizar um framework como Laravel, Symfony, Zend entre outros...