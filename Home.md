# Wave Panel Wiki

Welcome to the official Wave Panel Wiki! This documentation serves as a comprehensive guide to understanding, installing, configuring, and managing the Wave Panel. Whether you are a developer, administrator, or just starting, this wiki will walk you through everything you need to know.

---

## Table of Contents

1. [[Introduction](https://chatgpt.com/c/678d8389-a218-800e-ba08-7d7f0de00625#introduction)](#introduction)
2. [[Features](https://chatgpt.com/c/678d8389-a218-800e-ba08-7d7f0de00625#features)](#features)
3. [[System Requirements](https://chatgpt.com/c/678d8389-a218-800e-ba08-7d7f0de00625#system-requirements)](#system-requirements)
4. [[Installation](https://chatgpt.com/c/678d8389-a218-800e-ba08-7d7f0de00625#installation)](#installation)
5. [[Configuration](https://chatgpt.com/c/678d8389-a218-800e-ba08-7d7f0de00625#configuration)](#configuration)
6. [[Managing Wave Panel](https://chatgpt.com/c/678d8389-a218-800e-ba08-7d7f0de00625#managing-wave-panel)](#managing-wave-panel)
7. [[Frequently Asked Questions](https://chatgpt.com/c/678d8389-a218-800e-ba08-7d7f0de00625#frequently-asked-questions)](#frequently-asked-questions)
8. [[Contributing](https://chatgpt.com/c/678d8389-a218-800e-ba08-7d7f0de00625#contributing)](#contributing)
9. [[Support](https://chatgpt.com/c/678d8389-a218-800e-ba08-7d7f0de00625#support)](#support)

---

## Introduction

Wave Panel is a powerful, open-source server management panel designed for modern hosting needs. Its intuitive interface, robust feature set, and modular architecture make it an excellent choice for managing game servers, web applications, and more. Inspired by platforms like Pterodactyl, Wave Panel aims to provide an even more user-friendly and scalable solution.

---

## Features

Wave Panel offers a wide range of features to meet diverse hosting requirements:

- **Intuitive UI:** A clean, responsive interface optimized for ease of use.
- **Game Server Management:** Seamlessly create, manage, and monitor game servers.
- **Modular Architecture:** Add or remove modules based on your specific needs.
- **API Integration:** Robust API for developers to extend and customize functionality.
- **Multi-User Support:** Role-based access control for team management.
- **Security:** Built-in measures like two-factor authentication (2FA) and activity logging.
- **Scalability:** Easily scale to manage multiple nodes and servers.
- **Docker Integration:** Containerized server management for efficiency and isolation.
- **Real-Time Monitoring:** View live statistics and resource usage.

---

## System Requirements

To install and run Wave Panel, ensure your system meets the following minimum requirements:

### Server Requirements

- **Operating System:** Ubuntu 20.04 LTS or higher (recommended), CentOS 8, Debian 10+
- **Processor:** 2 GHz dual-core CPU or higher
- **Memory:** Minimum 4 GB RAM (8 GB recommended)
- **Storage:** 20 GB SSD (for panel) + additional space for server data
- **Network:** Stable internet connection with open ports (default: 80/443 for the panel)

### Software Dependencies

- **Web Server:** Nginx or Apache
- **Database:** MySQL 8.0 or MariaDB 10+
- **PHP:** Version 8.1+
  - Required extensions: `bcmath`, `ctype`, `fileinfo`, `json`, `mbstring`, `openssl`, `PDO`, `tokenizer`, `xml`, `zip`
- **Node.js:** Latest LTS version
- **Docker:** Latest stable version with Docker Compose

---

## Installation

Follow these steps to install Wave Panel on your server:

### Step 1: Update Your Server

```bash
sudo apt update && sudo apt upgrade -y
```

### Step 2: Install Dependencies

Install required software packages:

```bash
sudo apt install nginx mysql-server php php-cli php-fpm unzip curl -y
```

### Step 3: Download Wave Panel

Clone the Wave Panel repository:

```bash
git clone https://github.com/your-repo/wave-panel.git /var/www/wave-panel
```

### Step 4: Set Permissions

Ensure the web server can access the panel files:

```bash
sudo chown -R www-data:www-data /var/www/wave-panel
```

### Step 5: Configure the Web Server

Set up Nginx or Apache to serve the Wave Panel. Example Nginx configuration:

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    root /var/www/wave-panel/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|otf|eot)$ {
        expires max;
        log_not_found off;
    }
}
```

### Step 6: Install Composer Dependencies

Navigate to the Wave Panel directory and install dependencies:

```bash
cd /var/www/wave-panel
composer install
```

### Step 7: Configure Environment

Copy and edit the `.env` file:

```bash
cp .env.example .env
nano .env
```

Set the database and other required configurations.

### Step 8: Finalize Installation

Run the setup command to complete the installation:

```bash
php artisan wave:install
```

---

## Configuration

Once installed, you can configure additional settings to tailor Wave Panel to your needs:

1. **Admin User Setup:**
   - Log in with the default credentials provided during installation.
   - Change the admin password immediately.

2. **API Configuration:**
   - Generate API keys for integrations and external applications.

3. **Node Management:**
   - Add nodes to manage servers.
   - Configure ports and security settings.

4. **Customization:**
   - Modify the UI, themes, or branding as needed.
   - Install additional modules for enhanced functionality.

---

## Managing Wave Panel

### Starting and Stopping Services

To manage Wave Panel services:

```bash
sudo systemctl start wave-panel
sudo systemctl stop wave-panel
sudo systemctl restart wave-panel
```

### Updating Wave Panel

Keep your panel up to date with:

```bash
git pull origin main
composer install
php artisan migrate
```

### Backups

Regularly back up your panel and server data:

```bash
tar -czvf wave-panel-backup.tar.gz /var/www/wave-panel
```

---

## Frequently Asked Questions

### 1. Can I run Wave Panel on Windows?
Currently, Wave Panel is optimized for Linux-based servers. Windows support is not available.

### 2. How do I reset my admin password?
Run the following command:

```bash
php artisan user:reset-password
```

### 3. Does Wave Panel support multi-language?
Yes, Wave Panel includes multi-language support. Configure your preferred language in the settings.

---

## Contributing

Wave Panel is an open-source project, and contributions are welcome! To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Submit a pull request with detailed descriptions.

---

## Support

If you encounter issues, please use the following channels for support:

- **GitHub Issues:** Report bugs and feature requests.
- **Community Forum:** Join discussions with other users.
- **Documentation:** Refer to this wiki for guidance.

---

Thank you for choosing Wave Panel. Enjoy managing your servers effortlessly!