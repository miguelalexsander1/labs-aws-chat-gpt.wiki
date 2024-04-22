Welcome to the labs-aws-chat-gpt wiki!

Solicitação de Tarefa: Construção de Laboratório de Estudo na Nuvem da AWS

Contexto:

Caro Analista de Cloud,

A nossa empresa, a CloudTech Solutions, está buscando fortalecer a nossa equipe de arquitetos de soluções júnior. Para isso, estamos iniciando um programa de treinamento que visa capacitar os novos membros da equipe, fornecendo-lhes as habilidades necessárias para projetar, implementar e gerenciar infraestruturas na nuvem. Como parte desse programa, estamos solicitando que você crie um laboratório de estudo na nuvem AWS.

Objetivo do Laboratório:

O objetivo deste laboratório é criar um portfólio no GitHub, onde serão desenvolvidos e documentados projetos práticos utilizando os serviços da AWS. O foco principal será maximizar o uso de recursos gratuitos ou de baixo custo.

Recursos Gratuitos ou de Baixo Custo Utilizados:

Amazon S3 (Simple Storage Service): Será utilizado o nível gratuito para armazenar o código-fonte e os arquivos estáticos do portfólio.
Amazon EC2 (Elastic Compute Cloud): Vamos utilizar a camada gratuita para hospedar a aplicação web do portfólio.
Amazon Lightsail: Vamos utilizar a camada gratuita para hospedar um banco de dados MySQL.
Amazon CloudWatch: Vamos utilizar a camada gratuita para monitorar os recursos e definir alertas.
GitHub: Usaremos o GitHub para hospedar o portfólio.
Estrutura dos Níveis de Complexidade:

Nível Iniciante:

No nível iniciante, o foco será na criação de um portfólio simples com uma página estática hospedada no Amazon S3.

Nível Intermediário:

No nível intermediário, iremos adicionar dinamismo ao portfólio, introduzindo uma aplicação web hospedada no Amazon EC2 para exibir informações dinâmicas.

Nível Avançado:

No nível avançado, vamos integrar um banco de dados MySQL hospedado no Amazon Lightsail à aplicação web, permitindo a exibição de dados dinâmicos a partir do banco de dados.

Infraestrutura Mista:

Nível Iniciante:
Serviço Utilizado: Amazon S3
Descrição:
Criar um bucket no Amazon S3 para armazenar os arquivos estáticos do portfólio, como HTML, CSS, e JavaScript.
Configurar o bucket para hospedar um site estático.
Criar e configurar uma página simples HTML para exibir informações do portfólio.
Fornecer uma URL acessível publicamente.
Nível Intermediário:
Serviços Utilizados: Amazon S3, Amazon EC2
Descrição:
Utilizar o bucket do Amazon S3 existente para armazenar os arquivos estáticos do portfólio.
Criar uma instância EC2 para hospedar a aplicação web dinâmica.
Configurar o servidor web na instância EC2.
Conectar a instância EC2 ao bucket do S3 para fornecer os arquivos estáticos.
Desenvolver uma aplicação web simples (por exemplo, usando Flask ou Node.js) para exibir informações dinâmicas.
Fornecer uma URL acessível publicamente.
Nível Avançado:
Serviços Utilizados: Amazon S3, Amazon EC2, Amazon Lightsail
Descrição:
Utilizar o bucket do Amazon S3 existente para armazenar os arquivos estáticos do portfólio.
Utilizar a instância EC2 existente para hospedar a aplicação web dinâmica.
Configurar um banco de dados MySQL hospedado no Amazon Lightsail.
Conectar a aplicação web à instância do Lightsail para exibir informações dinâmicas.
Desenvolver uma aplicação web que recupere e exiba informações do banco de dados.
Fornecer uma URL acessível publicamente.
Detalhamento da Implementação:

Nível Iniciante:Amazon S3:
Criar um bucket no Amazon S3:
arduino
Copy code
aws s3 mb s3://meu-portfolio-bucket
Configurar o bucket para hospedar um site estático:
perl
Copy code
aws s3 website s3://meu-portfolio-bucket --index-document index.html
Fazer o upload da página HTML estática:
bash
Copy code
aws s3 cp index.html s3://meu-portfolio-bucket
Resultado:
O portfólio estático estará disponível em: http://meu-portfolio-bucket.s3-website-us-east-1.amazonaws.com
Nível Intermediário:Amazon S3:
Manter o bucket do Amazon S3 existente.
Amazon EC2:
Criar uma instância EC2 usando a camada gratuita do tipo t2.micro.
Configurar um servidor web na instância EC2 (por exemplo, Apache ou Nginx).
Conectar a instância EC2 ao bucket do S3 para fornecer os arquivos estáticos.
Fazer o upload da aplicação web dinâmica para a instância EC2.
Resultado:
O portfólio estará disponível em: http://<IP_da_Instância_EC2>
Nível Avançado:Amazon S3:
Manter o bucket do Amazon S3 existente.
Amazon EC2:
Manter a instância EC2 existente.
Amazon Lightsail:
Criar uma instância de banco de dados MySQL usando a camada gratuita do Amazon Lightsail.
Configurar o banco de dados e permitir o acesso a partir da instância EC2.
Resultado:
O portfólio estará disponível em: http://<IP_da_Instância_EC2>Instruções para Atualização do Portfólio no GitHub:
Criar um repositório no GitHub para hospedar o código do portfólio.
Fazer o upload dos arquivos do portfólio para o repositório.
Atualizar o portfólio no Amazon S3 ou na instância EC2 conforme necessário.
Espero que estas instruções sejam úteis. Não hesite em contactar-me se precisar de mais alguma orientação.

Por favor, consulte a versão revisada da solicitação de tarefa:

