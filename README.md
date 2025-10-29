# sg-fundos-ce
Sistema Gerenciador de Fundos de Receita

# 🚀 sgfundos

Sistema de **Gestão de Fundos** desenvolvido em **CodeIgniter 3** com **PHP 8**, **MariaDB** e **Bulma.io**.  
Uma aplicação moderna, leve e eficiente para o controle de movimentações nos fundos de receita, despesas, débitos, créditos e relatórios de desempenho.

---

## 🧩 Tecnologias Utilizadas

- ⚙️ [CodeIgniter 3](https://codeigniter.com/)
- 💻 [PHP 8+](https://www.php.net/)
- 🗄️ [MariaDB](https://mariadb.org/)
- 🎨 [Bulma.io](https://bulma.io/) (framework CSS)
- 🌐 Servidor Web: **Apache 2.4+**

---

## 📦 Requisitos do Sistema

Antes de iniciar a instalação, verifique se o ambiente atende aos seguintes requisitos:

| Requisito | Versão mínima |
|------------|----------------|
| PHP | 8.0 |
| Apache | 2.4 |
| MariaDB | 10.4 |
| Composer | 2.x (opcional, se quiser gerenciar dependências) |

---

## ⚙️ Instalação

### 1️⃣ Clone o repositório

```bash
git clone https://github.com/SEU_USUARIO/sgfundos.git


Entre na pasta do projeto:
cd sgfundos

2️⃣ Configure o ambiente

Crie o arquivo .env (ou use o application/config/config.php) e ajuste as configurações básicas:
cp .env.example .env

Em seguida, configure as variáveis de conexão com o banco de dados:

DB_HOST=localhost
DB_USER=root
DB_PASS=sua_senha
DB_NAME=sgfundos

💡 Caso o .env não seja usado, configure diretamente no arquivo
application/config/database.php

3️⃣ Crie o banco de dados

No terminal do MariaDB:
CREATE DATABASE sgfundos CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

Em seguida, importe o arquivo SQL com a estrutura inicial:
mysql -u root -p sgfundos < database/sgfundos.sql

4️⃣ Configure o servidor Apache

Adicione um virtual host (em /etc/apache2/sites-available/sgfundos.conf):

<VirtualHost *:80>
    ServerName sgfundos.local
    DocumentRoot /var/www/html/sgfundos

    <Directory /var/www/html/sgfundos>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>

Ative o site e o módulo de reescrita:
sudo a2enmod rewrite
sudo a2ensite sgfundos.conf
sudo systemctl reload apache2

5️⃣ Teste o sistema

Abra no navegador:
http://sgfundos.local

Se tudo estiver certo, o painel inicial do sgfundos será exibido 🎉

🎨 Estilo e Layout

O frontend utiliza Bulma.io
, garantindo um design moderno, responsivo e leve.
Você pode personalizar o tema em:

assets/css/custom.css

🧰 Estrutura do Projeto

sgfundos/
├── application/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── views/
│   └── ...
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
├── system/               # Núcleo do CodeIgniter
├── database/
│   └── sgfundos.sql
└── index.php

