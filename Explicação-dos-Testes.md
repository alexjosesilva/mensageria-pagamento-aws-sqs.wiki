**Explicação dos Testes**

```
testProcessPayment_SellerNotFound
-  Verifica se a exceção é lançada quando o vendedor não é encontrado.
testProcessPayment_BillingNotFound
- Verifica se a exceção é lançada quando a fatura não é encontrada.
testProcessPayment_ValidPartialPayment
- Testa um pagamento parcial válido e verifica se a mensagem é enviada para a fila correta.
testProcessPayment_ValidTotalPayment
- Testa um pagamento total válido e verifica se a mensagem é enviada.
testProcessPayment_ValidExcessPayment
- Testa um pagamento excedente e verifica se a mensagem é enviada.
testProcessPayment_MultiplePayments
- Testa o processamento de múltiplos pagamentos e verifica se a mensagem é enviada para cada um.
```

Executando os Testes
Para executar os testes, você pode usar o seguinte comando:

`
./gradlew test
`

Após a execução, você deve ver os resultados dos testes, indicando se passaram ou falharam. A cobertura de testes pode ser verificada conforme descrito anteriormente usando o JaCoCo.

Essa classe de teste cobre os principais cenários da classe PaymentService, garantindo que sua lógica esteja funcionando corretamente.
