Welcome to the mensageria-pagamento-aws-sqs wiki!

Este projeto é uma solução de processamento de pagamentos, onde vendedores e faturas são validados antes de enviar os dados para diferentes filas do AWS SQS. Dependendo do valor pago, o sistema determina se o pagamento foi parcial, total ou excedente, e envia os dados para a fila correspondente. Além disso, o projeto utiliza o banco de dados H2 para armazenar os dados localmente e simular a persistência em um ambiente de desenvolvimento.



