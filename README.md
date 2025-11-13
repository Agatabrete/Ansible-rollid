# Ansible Role: Nginx

Paigaldab Nginx web serveri. Toetab mitut keskkonda (dev, staging, prod).

## Muutujad

Kohustuslikud (määra playbook'is):
- nginx_environment: "production"
- site_title: "My Site"
- site_color: "#00AA00"

Valikulised:
- nginx_workers: 2 (default: CPU arv)
- nginx_port: 80
- nginx_hostname: "localhost"

## Näide

Development:
- role: nginx
  vars:
    nginx_environment: "development"
    nginx_workers: 1

Production:
- role: nginx
  vars:
    nginx_environment: "production"
    nginx_workers: 4

## Test

ansible-playbook -i inventory dev.yml
ansible-playbook -i inventory prod.yml

## Author

Agata Brete Jõpisleg