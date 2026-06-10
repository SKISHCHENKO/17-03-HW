# Домашнее задание к занятию 3 «Использование Ansible»

## Основная часть
- Допишите playbook: нужно сделать ещё один play, который устанавливает и настраивает LightHouse.  
- При создании tasks рекомендую использовать модули: get_url, template, yum, apt.  
- Tasks должны: скачать статику LightHouse, установить Nginx или любой другой веб-сервер, настроить его конфиг для открытия LightHouse, запустить веб-сервер.  
- Подготовьте свой inventory-файл prod.yml.  
- Запустите ansible-lint site.yml и исправьте ошибки, если они есть.     
- Попробуйте запустить playbook на этом окружении с флагом --check.  
- Запустите playbook на prod.yml окружении с флагом --diff. Убедитесь, что изменения на системе произведены.  
- Повторно запустите playbook с флагом --diff и убедитесь, что playbook идемпотентен.  
- Подготовьте README.md-файл по своему playbook. В нём должно быть описано: что делает playbook, какие у него есть параметры и теги.  
- Готовый playbook выложите в свой репозиторий, поставьте тег 08-ansible-03-yandex на фиксирующий коммит, в ответ предоставьте ссылку на него.  

Проект создаёт в Yandex Cloud три ВМ через Terraform и затем настраивает их через Ansible.

Terraform создаёт:

- новую VPC-сеть;
- подсеть;
- security groups;
- 3 ВМ Ubuntu 22.04:
  - `clickhouse-01`;
  - `vector-01`;
  - `lighthouse-01`;
- публичный IP для каждой ВМ;
- Ansible inventory `ansible/prod.yml` автоматически из фактических IP-адресов ВМ.

Ansible устанавливает:

- ClickHouse на группе `clickhouse`;
- Vector на группе `vector`;
- LightHouse + nginx на группе `lighthouse`.

Каждая ВМ получает публичный IP:

```hcl
network_interface {
  subnet_id = yandex_vpc_subnet.this.id
  nat       = true
}
```

Поэтому Ansible подключается напрямую:

```yaml
clickhouse-01:
  ansible_host: "<public-ip-from-terraform>"
```

## Структура проекта

```text
.
├── terraform
│   ├── ansible_inventory.tf
│   ├── instances.tf
│   ├── locals.tf
│   ├── network.tf
│   ├── outputs.tf
│   ├── provider.tf
│   ├── templates
│   │   └── prod.yml.tftpl
│   ├── terraform.tfvars.example
│   ├── variables.tf
│   └── versions.tf
└── ansible
    ├── ansible.cfg
    ├── group_vars
    │   └── all.yml
    ├── site.yml
    └── templates
        ├── clickhouse-listen.xml.j2
        ├── lighthouse.nginx.conf.j2
        └── vector.yaml.j2
```

## 1. Подготовка Yandex CLI


```bash
yc config list
```

```bash
export YC_TOKEN=$(yc iam create-token)
export YC_CLOUD_ID=$(yc config get cloud-id)
export YC_FOLDER_ID=$(yc config get folder-id)
```


## 2. Настройка Terraform-переменных

Перейди в каталог Terraform:

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
nano terraform.tfvars
```

Минимально нужно заменить публичный SSH-ключ:

```hcl
ssh_public_key = "ssh-ed25519 AAAA... user@example"
```

Удобно вставить ключ командой:

```bash
cat ~/.ssh/id_ed25519.pub
```


## 3. Создание ВМ

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

После `apply` Terraform покажет outputs:

```text
vm_public_ips = {
  clickhouse = "..."
  vector     = "..."
  lighthouse = "..."
}

lighthouse_url = "http://.../"
ansible_inventory = ".../ansible/prod.yml"
```

## 4. Проверка inventory

```bash
cd ../ansible
cat prod.yml
ansible-inventory -i prod.yml --list
ansible all -i prod.yml -m ping
```

Ожидаемый результат:

```text
clickhouse-01 | SUCCESS
vector-01     | SUCCESS
lighthouse-01 | SUCCESS
```

## 5. Проверка ansible-lint

```bash
ansible-lint site.yml
```


## 6. Запуск playbook в check-mode

```bash
ansible-playbook -i prod.yml site.yml --check
```


## 7. Боевой запуск с diff

```bash
ansible-playbook -i prod.yml site.yml --diff
```

Playbook выполнит три play:

1. `Prepare all hosts` — общие пакеты.
2. `Install and configure ClickHouse` — ClickHouse server/client, база и таблица.
3. `Install and configure Vector` — Vector и конфиг отправки demo logs в ClickHouse.
4. `Install and configure LightHouse` — nginx и статика LightHouse.

## 8. Повторный запуск для идемпотентности

```bash
ansible-playbook -i prod.yml site.yml --diff
```

Во втором запуске большая часть задач должна быть `ok`, а не `changed`.

## 9. Проверка сервисов

ClickHouse:

```bash
ansible clickhouse -i prod.yml -b -m service -a "name=clickhouse-server state=started"
ansible clickhouse -i prod.yml -m command -a "clickhouse-client --query 'SHOW DATABASES'"
```

Vector:

```bash
ansible vector -i prod.yml -b -m service -a "name=vector state=started"
ansible vector -i prod.yml -b -m command -a "vector validate /etc/vector/vector.yaml"
```

LightHouse:

```bash
ansible lighthouse -i prod.yml -b -m service -a "name=nginx state=started"
ansible lighthouse -i prod.yml -m uri -a "url=http://127.0.0.1/ status_code=200"
```

## 10. Теги Ansible

 `common`     - Общая подготовка всех хостов 
 `clickhouse` - Установка и настройка ClickHouse 
 `vector`     - Установка и настройка Vector 
 `lighthouse` - Установка и настройка LightHouse/nginx 

Примеры:

```bash
ansible-playbook -i prod.yml site.yml --tags clickhouse
ansible-playbook -i prod.yml site.yml --tags vector
ansible-playbook -i prod.yml site.yml --tags lighthouse
```

## 11. Публикация в GitHub


```bash
git init
git add .
git commit -m "Add Terraform and Ansible for ClickHouse Vector LightHouse"
git remote add origin https://github.com/<USER>/<REPO>.git
git push -u origin main
```

```bash
git tag 08-ansible-03-yandex
git push origin 08-ansible-03-yandex
```

## 12. Скриншоты

Создание ВМ: ![Создание ВМ](img/task3_1.png)

Проверка -check
ansible-playbook -i prod.yml site.yml --check : ![check](img/task3_2.png)

Проверка идемпотентности : 
ansible-playbook -i prod.yml site.yml --diff ![diff](img/task3_3.png)
