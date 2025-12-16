# LEMP-And-LEMP-Into-LAMP-Conversion-Project

## LEMP Stack Deployment With Variable using Ansible
### Project Overview

This project demonstrates deployment of a LEMP Stack (Linux, Nginx, MariaDB, PHP) on Amazon Linux using Ansible with variables. Using variables makes the playbook reusable, flexible, and easy to manage for different environments.

### What is LEMP Stack?

- L – Linux (Amazon Linux)

- E – Nginx (Web Server)

- M – MariaDB (Database Server)

- P – PHP (Server-side Scripting Language)

![](./Img/lemp-architecture.webp)

### Project Structure

     lemp/
     ├── lemp_with_var.yml
     ├── Img/
     └── README.md

### Tools & Technologies Used

- Ansible

- Amazon Linux

- Nginx

- MariaDB

- PHP & PHP-FPM

- YAML

### Ansible Playbook Functionality

- The Ansible playbook performs the following tasks:

- EC2 Instance
- Install Nginx web server

- Install MariaDB database server

- Install PHP and PHP-FPM

- Start and enable all services

- Ensure services run automatically on reboot

### EC2 Instance
![](./Img/instance.png)

### How to Run the Project

1. Clone the repository
     
       git clone <your-repo-url>

2. Run the Ansible playbook
     
       ansible-playbool lemp_with_var.yml

![](./Img/lemp-run.png)

### Output
![](./Img/lemp-output.png)


## LEMP to LAMP Conversion using Ansible (With Variables)

### Project Overview

This project demonstrates how to convert an existing LEMP stack (Linux, Nginx, MariaDB, PHP) into a LAMP stack (Linux, Apache, MariaDB, PHP) using Ansible with variables on Amazon Linux.

Using variables makes the playbook flexible, reusable, clean. This project also highlights handling port 80 conflicts during stack migration.


### Project Structure

     lemp_to_lamp_with_variables/
     ├── lemp_into_lamp_var.yml
     ├── Img/
     └── README.md
### Why Convert LEMP to LAMP?
- Apache supports 

- Easier PHP integration

- Common enterprise usage

- Good real-world DevOps migration example

### Why Use Variables in Ansible?

- Avoid hardcoding values

- Easy environment changes

- Better maintainability

- Professional DevOps practice

### Stack Details
#### 1. Before Conversion (LEMP)

- Linux (Amazon Linux)

- Nginx (Web Server)

- MariaDB (Database)

- PHP / PHP-FPM

#### 2. After Conversion (LAMP)

- Linux (Amazon Linux)

- Apache (httpd)

- MariaDB (Database)

- PHP / PHP-FPM

### Variables File
   
    vars:
     new_pkg: httpd
     web_pkg: nginx # hard codeing
     db_pkg: mariadb105-server
     php_pkg:
      - php
      - php-fpm
     web_service: nginx
     db_service: mariadb
     php_service: php-fpm
    new_pkg_service: httpd
    web_file_path: /var/www/html/index.php


### How to Run the Playbook

    ansible-playbook lemp_into_lamp_var.yml

![](./Img/lemp-run.png)

### Important Note (Port Conflict)

Apache and Nginx both use port 80.

To avoid conflict:

- Nginx is stopped and disabled before starting Apache


## Output

![](./Img/convert%20lemp%20into%20lamp%20output.png)

##  Key Learning Outcomes

- Stack migration using Ansible

- Use of variables for clean automation

- Understanding port conflicts

- Service management in Linux

## Conclusion

This project successfully converts a LEMP stack into a LAMP stack using Ansible variables. It demonstrates real-world DevOps automation, clean code practices, and effective service migration.

## Author

Pooja Jadhav

