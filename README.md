# 🚀 Déploiement de Wave avec Ansible

## 📌 À propos

Ce projet utilise l'application open source **Wave** (Laravel SaaS starter kit).

👉 Je ne suis pas l’auteur de l’application, mais j’ai réalisé :

* L’installation et la configuration d’Ansible
* La mise en place d’une connexion SSH sécurisée
* L’automatisation complète du déploiement de Wave avec Ansible

---

## 🎯 Objectifs

* Automatiser le déploiement d'une application web
* Mettre en place une infrastructure reproductible
* Utiliser Ansible pour le provisioning

---

## ⚙️ Prérequis

* Ubuntu 22.04
* Accès sudo
* Connexion Internet

---

# 🧩 Installation d’Ansible (Machine Master)

## 1. Mise à jour du système

```bash
sudo apt update && sudo apt upgrade -y
```

## 2. Installer Ansible

```bash
sudo apt install software-properties-common -y
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible -y
```

## 3. Vérifier l'installation

```bash
ansible --version
```

---

# 🔐 Configuration SSH

## 1. Générer une clé SSH

```bash
ssh-keygen -t rsa -b 4096
```

## 2. Copier la clé vers la machine distante

```bash
ssh-copy-id noc@173.240.15.234
```

👉 Accepter avec `yes`, puis entrer le mot de passe de la machine distante.

## 3. Tester la connexion

```bash
ssh noc@173.240.15.234
```

✔️ Si aucune demande de mot de passe → connexion OK

---

# 📁 Configuration de l’inventaire Ansible

Créer un fichier :

```bash
nano inventory.ini
```

Ajouter :

```ini
[myservers]
173.240.15.234
```

👉 Alternative : modifier `/etc/ansible/hosts`

---

# 🧪 Test de connexion avec Ansible

```bash
ansible -i inventory.ini myservers -m ping
```

Résultat attendu :

```json
173.240.15.234 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

# 🚀 Playbook de déploiement Wave

## 📄 Fichier : `wave.yml`

```yaml
---
- hosts: myservers
  remote_user: noc
  become: yes

  vars:
    wave_dir: /var/www/wave
    app_url: "173.240.15.234"
    db_name: "wave"
    db_user: "wave-user"
    db_password: "wave23"

  tasks:
    - name: Mettre à jour le serveur
      apt:
        update_cache: yes
        upgrade: dist

    - name: Installer les dépendances PHP et Composer
      apt:
        name:
          - php8.1
          - php8.1-cli
          - php8.1-fpm
          - php8.1-mysql
          - php8.1-xml
          - php8.1-mbstring
          - php8.1-curl
          - php8.1-zip
          - php8.1-bcmath
          - php8.1-gd
          - unzip
          - curl
          - git
          - nginx
          - mysql-server
          - python3-pip
          - pkg-config
          - libmysqlclient-dev
        state: present

    - name: Installer mysqlclient pour Python 3
      pip:
        name: mysqlclient
        executable: pip3

    - name: Installer Composer
      shell: |
        curl -sS https://getcomposer.org/installer | php
        mv composer.phar /usr/local/bin/composer

    - name: Redémarrer PHP-FPM
      service:
        name: php8.1-fpm
        state: restarted

    - name: Configurer MySQL
      mysql_user:
        name: "{{ db_user }}"
        password: "{{ db_password }}"
        priv: '{{ db_name }}.*:ALL'
        host: '%'
        state: present

    - name: Créer la base de données Wave
      mysql_db:
        name: "{{ db_name }}"
        state: present

    - name: Changer le propriétaire du répertoire Wave
      file:
        path: "{{ wave_dir }}"
        owner: noc
        group: noc
        state: directory

    - name: Ajouter le répertoire Wave comme sûr pour Git
      command: git config --global --add safe.directory "{{ wave_dir }}"
      become: no
      become_user: noc

    - name: Cloner le projet Wave
      git:
        repo: 'https://github.com/thedevdojo/wave.git'
        dest: "{{ wave_dir }}"
        version: main

    - name: Copier le fichier .env
      copy:
        src: "{{ wave_dir }}/.env.example"
        dest: "{{ wave_dir }}/.env"
        remote_src: yes

    - name: Mettre à jour le fichier .env
      lineinfile:
        path: "{{ wave_dir }}/.env"
        regexp: "{{ item.regexp }}"
        line: "{{ item.line }}"
      loop:
        - { regexp: '^APP_URL=', line: "APP_URL=http://{{ app_url }}" }
        - { regexp: '^DB_CONNECTION=', line: "DB_CONNECTION=mysql" }
        - { regexp: '^DB_HOST=', line: "DB_HOST=127.0.0.1" }
        - { regexp: '^DB_PORT=', line: "DB_PORT=3306" }
        - { regexp: '^DB_DATABASE=', line: "DB_DATABASE={{ db_name }}" }
        - { regexp: '^DB_USERNAME=', line: "DB_USERNAME={{ db_user }}" }
        - { regexp: '^DB_PASSWORD=', line: "DB_PASSWORD={{ db_password }}" }

    - name: Installer les dépendances PHP avec Composer
      command: chdir="{{ wave_dir }}" composer install --no-interaction

    - name: Exécuter les migrations et initialiser la base de données
      shell: |
        php artisan migrate
        php artisan db:seed
        php artisan key:generate
      args:
        chdir: "{{ wave_dir }}"

    - name: Créer la configuration Nginx pour Wave
      copy:
        dest: /etc/nginx/sites-available/wave
        content: |
          server {
              listen 80;
              server_name {{ app_url }};
              root {{ wave_dir }}/public;
              index index.php index.html index.htm;

              location / {
                  try_files $uri $uri/ /index.php?$query_string;
              }

              location ~ \.php$ {
                  include snippets/fastcgi-php.conf;
                  fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
                  fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                  include fastcgi_params;
              }
          }

    - name: Activer la configuration Nginx
      file:
        src: /etc/nginx/sites-available/wave
        dest: /etc/nginx/sites-enabled/wave
        state: link

    - name: Vérifier la configuration Nginx
      command: nginx -t

    - name: Redémarrer Nginx
      service:
        name: nginx
        state: restarted

    - name: Attribuer les permissions correctes pour le projet
      file:
        path: "{{ wave_dir }}"
        state: directory
        owner: www-data
        group: www-data
        mode: '0755'
        recurse: yes

    - name: Attribuer les permissions correctes pour le répertoire public
      file:
        path: "{{ wave_dir }}/public"
        state: directory
        owner: www-data
        group: www-data
        mode: '0755'
        recurse: yes


---

# ▶️ Exécution du playbook

```bash
ansible-playbook wave.yml -i /etc/ansible/hosts -vv
```

---

# 📊 Résumé

1. Installer Ansible
2. Configurer SSH
3. Ajouter la machine distante
4. Tester avec Ansible
5. Déployer Wave automatiquement

---

# 🔗 Projet original

Wave est une application open source disponible ici :
https://github.com/thedevdojo/wave

---

# 👩‍💻 Auteur

Mhiri Mariem

---

# 🚀 Améliorations futures

* Déploiement avec Docker
* CI/CD (GitLab CI / GitHub Actions)
* Monitoring (Prometheus / Grafana)
* HTTPS avec Let's Encrypt

