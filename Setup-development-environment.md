# CONFIGURAÇÃO DO AMBIENTE

OS: Debian Jessie 8.10

PHP: 7.0.26

Magento: 2.2.2

Apache: 2.4.10

MySQL: 5.7.20

**REPRODUZINDO AMBIENTE (DOCKER)**

O primeiro comando, cria o container com recursos necessários e as configurações acima. Após esse comando aguardar alguns segundos para inicialização de todos serviços da imagem, para conferir se está pronta para prosseguir, acesse 127.0.0.1 do navegador até ver a home page do sample data do magento.

`docker run -p 80:80 -d --name magento2 thiagobarradas/magento2:2.2.2-php7.0`

Acessando o bash do container criado:

`docker exec -it magento2 bash`

**Instalando o módulo:**

`composer require mundipagg/mundipagg-magento2-module`

`composer updatephp bin/magento setup:upgradephp bin/magento setup:di:compile`