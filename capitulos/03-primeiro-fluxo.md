# Primeiro fluxo: receber um lead

1. Adicione o node **Webhook** (método POST).
2. Adicione **Edit Fields** para guardar nome e contato.
3. Adicione um **If**: o contato veio preenchido?
4. No caminho verdadeiro, grave em planilha e avise você por e-mail.
5. Termine com **Respond to Webhook** (configure o Webhook para responder por esse node).

Teste (troque pela URL de teste exibida no node):

```bash
curl -X POST "URL_DE_TESTE" -H "Content-Type: application/json" -d '{"nome":"Ana","contato":"ana@exemplo.com"}'
```

Depois de testar, ative ou publique o fluxo e use a URL de produção.

---

[⬅️ Anterior](02-instalar.md) · [📚 Sumário](../README.md) · [Próximo ➡️](04-boas-praticas.md)
