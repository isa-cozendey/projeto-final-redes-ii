# Redes II — Laboratório de serviços de rede

Laboratório didático com Docker Compose: DNS BIND9, Nginx com HTTPS e proxy
reverso, backend, FTP/FTPS, SFTP/SCP e Portainer. A rede Docker é dual-stack
(IPv4 e IPv6).

## Requisitos

- Docker Engine e Docker Compose v2
- OpenSSL
- Acesso à Internet para baixar as imagens e dependências na primeira execução

## Preparação local

Este repositório **não contém certificados, chaves privadas, hashes de senha,
logs, nem arquivos enviados ao servidor**. Gere os arquivos locais antes de
subir os serviços:

1. Crie a configuração local de senha:

   ```sh
   cp .env.example .env
   ```

   Edite `.env` e substitua `LAB_PASSWORD` por uma senha local forte. Não
   compartilhe nem versione esse arquivo.

2. Gere certificados autoassinados para o laboratório:

   ```sh
   mkdir -p web/certs ftp/certs

   openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -keyout web/certs/angelcorp.key \
     -out web/certs/angelcorp.crt \
     -subj '/CN=www.angelcorp.com.br' \
     -addext 'subjectAltName=DNS:www.angelcorp.com.br,DNS:portal.angelcorp.com.br'

   openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -keyout ftp/certs/ftp.key \
     -out ftp/certs/ftp.crt \
     -subj '/CN=ftp.angelcorp.com.br' \
     -addext 'subjectAltName=DNS:ftp.angelcorp.com.br'

   chmod 600 web/certs/*.key ftp/certs/*.key
   ```

   São certificados de teste autoassinados; não os use em produção.

3. Crie o arquivo local de autenticação HTTP Basic. O formato APR1 é usado para
   compatibilidade com a imagem Nginx do laboratório:

   ```sh
   mkdir -p web/conf.d
   docker run --rm -it httpd:alpine htpasswd -n -m aluno > web/conf.d/.htpasswd
   ```

   Digite uma senha quando solicitado. Use a mesma senha de `.env` se quiser
   seguir os comandos didáticos; o repositório não contém o hash gerado.

4. Valide e inicie o laboratório:

   ```sh
   docker compose config --quiet
   docker compose up -d --build
   docker compose ps
   ```

## Endereços locais

| Serviço | Endereço/porta no host |
|---|---|
| Site HTTPS | `https://localhost:8443` |
| HTTP | `http://localhost:8080` |
| Intranet 1 | `http://localhost:8081` |
| DNS | `127.0.0.1:5354` (TCP/UDP) |
| Portainer | `https://localhost:9443` |
| FTP/FTPS | `localhost:2121` |
| SFTP/SCP | `localhost:2222` |

O DNS interno usa o domínio de laboratório `angelcorp.com.br`. Os endereços
IPv6 pertencem ao prefixo de documentação `2001:db8:30::/64`; funcionam no
ambiente isolado e não são endereços públicos roteáveis.

## Credenciais

O usuário local de FTP/FTPS e SFTP/SCP é `aluno`; a senha vem de `LAB_PASSWORD`
em `.env`. A área web restrita também usa o usuário `aluno`, com o hash guardado
localmente em `web/conf.d/.htpasswd`.

Essas credenciais são somente para o laboratório. Não reutilize senhas pessoais
ou de outros serviços. Não deixe FTP em texto claro habilitado fora de uma
demonstração isolada.

## Notas de segurança

- Chaves privadas, certificados, `.env`, `.htpasswd`, a chave `rndc`, logs e
  arquivos enviados são ignorados pelo Git.
- O Docker socket está montado no Portainer, o que concede controle elevado
  sobre o Docker do host. Use somente numa máquina de laboratório confiável.
- O prefixo IPv6 e os nomes DNS são destinados a este laboratório, não a uma
  implantação pública.
- A configuração não é endurecida para produção.
