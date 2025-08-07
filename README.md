# Gerador de QR Code e Senhas

Projeto em Node.js com entrada via terminal para gerar:

- QR Codes a partir de links
- Senhas seguras com base em variáveis de ambiente

## Como usar

1. Clone o repositório
2. Instale as dependências e rode o projeto:
   ```bash
   npm install
   npm run start

3. Modifique o .env como quiser:
    ```
    PASSWORD_LENGTH=12
    UPPERCASE_LETTERS=true
    LOWERCASE_LETTERS=true
    NUMBERS=true
    SPECIAL_CHARACTERS=true
    ```