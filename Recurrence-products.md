Configurações de recorrência:
A primeira coisa que precisa ser feita para utilizar a funcionalidade é a criação de produtos recorrentes com base nos produtos da plataforma e configurá-los.

Em seu painel admin, acesse Mundipagg > Produtos recorrentes:
![](https://imgur.com/dd8cVfP.png)

Após isso, clique em Adicionar novo produto recorrente:
![](https://imgur.com/gpLZwkQ.png)

E então, você deverá escolher um produto já existente em sua loja pra torná-lo recorrente também:
![](https://imgur.com/undefined.png)

Após isso, basta configurar o seu produto recorrente da forma como entender ser melhor, você poderá:

Determinar os métodos de pagamento (cartão de crédito ou boleto)
Permitir ou não o parcelamento
Permitir que o produto seja vendido como recorrente, normal ou ambos
Além disso, as configurações de repetições:

Duração do intervalo/período
Tipo de Intervalo (mensal ou anual)
Preço recorrente (valor que será cobrado a cada ciclo)
Quantidade de ciclos que a assinatura terá

![](https://imgur.com/1Gc8TtU.png)

Após isso, seu produto recorrente está criado. Tendo a opção de realizar duas ações:

Editar o produto
Deletá-lo

![](https://imgur.com/Btlk9BV.png)

Feitas as configurações do produto recorrente, é possível, também, configurar as regras de recorrência de sua loja. No mesmo local de configurações gerais de pagamento, há também a aba de configurações de recorrência.

Podendo:

Habilitar ou não recorrência em sua loja
Demostrar preços recorrentes nos detalhes do produto
Permitir a compra de produtos recorrentes e produtos normais no mesmo carrinho
Em caso de negativa, customizar a mensagem de conflito
Permitir a compra de mais de um produto recorrente no mesmo carrinho
Em caso de negativa, customizar a mensagem de conflito

![](https://imgur.com/ra0cerJ.png)

Após todo o passo a passo, seus produtos recorrentes estarão disponíveis para serem comprador. E quando comprados, aparecerão na espaço Mundipagg > Assinaturas:

![](https://imgur.com/tOpATCn.png)


Podendo te dar acesso as faturas relativas a esta assinaturas e a ação de cancelamento da assinatura:

Obs.: dentro das faturas relativas a uma assinatura, também é possível realizar o seu cancelamento
![](https://imgur.com/c4uyhRv.png)

Interagindo via API
Para otimizar o fluxo de criação de produtos recorrentes e as ações relacionadas a assinatura como um todo, disponibilizamos uma API para que possa ser desenvolvida uma integração e automatizar esses fluxos manuais dependentes da interface da plataforma.

Por isso, desenvolvemos um collection no Postman para que tudo possa ser feito via API. Sendo possível:

Criar, editar e deletar produtos recorrentes
Listar e cancelar assinaturas
Listar e cancelar faturas
Gerar token de autenticação com a nossa API
Para geração do token e utilizá-lo na autenticação com a nossa API, é necessário utilizar usuário e senha como chaves para geração do token.

A url utilizada será: http://domíniodasualoja/rest/default/V1/mundipagg/recurrence

A collection está disponível no link: https://github.com/mundipagg/magento2/releases/tag/2.0.0-beta
Nome: Magento.2.-.Collection.Recorrencia.Mundipagg