# Terraform-модуль для управления ВМ

Модуль `modules/vm`, предназначенный для стандартизированного развертывания виртуальных машин в Yandex Cloud. Основная идея — использование единого кода для разных сценариев с возможностью подключения внешних дисков для данных. В папке `envs` подготовлены три независимых конфигурации, адаптированных под разные уровни нагрузки.

```
Task1Advanced
├── envs/
│   ├── dev/    
│   ├── stage/  
│   └── prod/   
├── examples.tf 
└── modules/
    └── vm/
        ├── main.tf
        ├── outputs.tf
        └── variables.tf
```

## Параметры модуля (Input)

| Параметр | Тип | Назначение |
| --- | --- | --- |
| `cpu_cores` | number | Требуемое число vCPU |
| `memory_gb` | number | Объем RAM в ГБ |
| `data_disk` | object({ size_gb, type }) | Конфигурация дополнительного диска |
| `subnet_id` | string | Подсеть для сетевого интерфейса |
| `ssh_public_key` | string | Ключ для доступа |
| `environment` | string | Тег окружения |
| `instance_name` | string (optional) | Явное имя ВМ |
| `boot_disk` | object({ size_gb, type }) | Параметры системного диска, по умолчанию 20 ГБ SSD |
| `nat` | bool | Выдавать ли публичный IP |
| `preemptible` | bool | Включать ли прерываемые ВМ |
| `core_fraction` | number | Доля vCPU (100 по умолчанию) |
| `image_family`, `platform_id`, `zone`, `ssh_username`, `labels`, `additional_metadata` | опциональные настройки |

## Возвращаемые значения (Output)

| Output | Описание |
| --- | --- |
| `instance_id`, `instance_name` | Идентификаторы ресурса |
| `public_ip`, `private_ip` | Сетевые адреса |
| `data_disk_id`, `data_disk_size_gb` | Сведения о подключенном диске |
| `labels`, `environment` | Итоговые теги |
| `ssh_command` | Готовая команда подключения |

## Порядок работы

1. Заполните необходимые переменные в файле `envs/<env>/terraform.tfvars` (укажите свои доступы и параметры ресурсов).
2. Запустите процесс инициализации и развертывания через терминал:

```bash
cd envs/dev
terraform init
terraform plan  -var-file="terraform.tfvars"
terraform apply -var-file="terraform.tfvars"
```

Аналогичные действия выполняются для окружений Stage и Prod в соответствующих директориях. Чтобы удалить созданные ресурсы, используйте команду `terraform destroy -var-file="terraform.tfvars"`.

## Описание предустановленных профилей

- **dev** — минимальная конфигурация: 2 vCPU, 4 ГБ RAM и диск на 30 ГБ. В целях экономии используются прерываемые инстансы с NAT.
- **stage** — сбалансированный вариант: 4 vCPU, 8 ГБ RAM и диск 60 ГБ. Работает на постоянной основе.
- **prod** — максимальная мощность: 8 vCPU, 16 ГБ RAM и диск на 120 ГБ. Стабильная работа без ограничений по производительности.

## Пример использования модуля

```hcl
module "vm" {
  source        = "./modules/vm"
  environment   = "analytics"
  instance_name = "analytics-api"
  cpu_cores     = 4
  memory_gb     = 8
  data_disk = {
    size_gb = 80
    type    = "network-ssd"
  }
  subnet_id       = "e9b1h0icgtq23md5ovl1"
  ssh_public_key  = file("~/.ssh/id_rsa.pub")
  ssh_username    = "ubuntu"
  labels = {
    service = "data-platform"
  }
}
```

Модуль полностью абстрагирован от конкретных значений окружения, что позволяет использовать его повторно в любых стеках через механизм `-var-file`.