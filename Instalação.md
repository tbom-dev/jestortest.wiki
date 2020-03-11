## Como Instalar o Projeto


\# Clonar o Repositório no Servidor
--------

1. Em seu servidor, clone este repositório:
  ```
  git clone https://github.com/thiagobs-webdev/jestortest.git
  ```

2. Entre no repositório:
  ```
  cd jestortest
  ```

3. Instale as dependências PHP via [Composer](https://getcomposer.org/):
  ```
  composer install
  ```

4. Crie seu **Banco de Dados** e **Importe** o arquivo _jestor\_test.sql_ contido neste repositório:
  
5. Configure os dados de acesso ao **Banco de Dados** no arquivo **Config** no diretório _source/Config_:
  ```
  "dbname" => "nome_de_seu_banco"
  "username" => "usuario",
  "passwd" => "senha",
  ```
5. Configure a **URL** do site no arquivo **Config** no diretório _source/Config_:
  ```
  "root" => "url_site"
  ```

6. Pronto, seu projeto já está funcional.

7. Obrigado!  \o/ :P