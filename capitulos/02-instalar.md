# Instalar com Docker

Para testar no seu computador, com Docker instalado:

```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Abra `http://localhost:5678` e crie o usuário. O volume guarda fluxos e credenciais.

Para uso permanente, a documentação recomenda **Docker Compose**, com HTTPS, backup e atualizações.

## Fontes
- [Documentação: Docker](https://docs.n8n.io/hosting/installation/docker)

---

[⬅️ Anterior](01-conceitos.md) · [📚 Sumário](../README.md) · [Próximo ➡️](03-primeiro-fluxo.md)
