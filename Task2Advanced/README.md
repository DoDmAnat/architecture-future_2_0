## Структура

```
Task2Advanced
├── envs/                 
│   └── <env>/            
├── scripts/
│   ├── setup-backend.sh  
│   └── validate-secrets.sh
└── .github/workflows/
    ├── terraform-plan.yml     
    ├── terraform-apply.yml    
    └── terraform-security.yml 
```

## Работа с модулем и переменными

Конфигурации окружений обращаются к исходному коду модуля из `Task1Advanced/modules/vm`. Настройка ресурсов выполняется через агрегированный объект `vm_profile`. Пример реализации для dev-среды (`envs/dev/main.tf`):

```hcl
module "vm_remote" {
  source        = "../../../Task1Advanced/modules/vm"
  environment   = "dev"
  instance_name = var.instance_name != "" ? var.instance_name : "dev-${var.service_name}"
  cpu_cores     = var.vm_profile.cpu_cores
  memory_gb     = var.vm_profile.memory_gb
  data_disk = {
    size_gb = var.vm_profile.data_disk_gb
    type    = var.vm_profile.disk_type
  }
  subnet_id      = var.subnet_id
  ssh_public_key = var.ssh_public_key
  nat            = var.vm_profile.enable_nat
  preemptible    = var.vm_profile.preemptible
  labels         = merge(local.labels_base, var.labels_override)
}
```

Файлы `terraform.tfvars` хранят только публичные параметры, в то время как чувствительные данные передаются в пайплайн через секреты GitHub.

## Удаленный Backend

Для каждого окружения предусмотрен отдельный `backend "s3"` с собственным ключом доступа. Вспомогательный скрипт `scripts/setup-backend.sh` выполняет следующие задачи:

1. Проверяет наличие ресурсов `STATE_BUCKET` и `LOCK_TABLE`.
2. Инициализирует бакет, активируя в нем шифрование и версионирование.
3. Подготавливает таблицу для управления блокировками.
4. Запускает `terraform init` для всех директорий в `envs/` с актуальными настройками бэкенда.

Для работы скрипта необходимо экспортировать `YC_ACCESS_KEY_ID` и `YC_SECRET_ACCESS_KEY`. Дополнительно можно переопределить `STATE_BUCKET`, `LOCK_TABLE`, `AWS_REGION`, `S3_ENDPOINT` или `DYNAMODB_ENDPOINT`.

## Автоматизация через GitHub Actions

| Workflow | Задача | Особенности |
| --- | --- | --- |
| `terraform-plan.yml` | Проверка конфигурации и `terraform plan` | Параллельный запуск через matrix, экспорт планов в артефакты |
| `terraform-apply.yml` | Применение изменений в облаке | Запуск вручную, поддержка механизма одобрения (Approvals) |
| `terraform-security.yml` | Анализ безопасности кода | Работает по расписанию, использует Checkov и tfsec |

Необходимые переменные репозитория (Variables):

| Переменная | Пример значения |
| --- | --- |
| `STATE_BUCKET` | `future20-terraform-state` |
| `LOCK_TABLE` | `future20-terraform-locks` |
| `S3_ENDPOINT` | `https://storage.yandexcloud.net` |
| `AWS_REGION` | `ru-central1` |

Необходимые секреты (Secrets), настраиваемые для каждого Environment:

| Секрет | Описание |
| --- | --- |
| `YC_ACCESS_KEY_ID` / `YC_SECRET_ACCESS_KEY` | Ключи доступа к S3 |
| `YANDEX_TOKEN` | Токен авторизации в Yandex Cloud |
| `YC_CLOUD_ID`, `YC_FOLDER_ID` | Идентификаторы целевого облака и папки |
| `YC_SUBNET_ID` | Идентификатор сети |
| `SSH_PUBLIC_KEY` | Публичный ключ для доступа к инстансу |

Скрипт `validate-secrets.sh` служит для быстрой проверки наличия всех обязательных переменных, таких как `YC_ACCESS_KEY_ID`, `YC_SECRET_ACCESS_KEY`, `TF_VAR_yandex_token` и прочих. Список проверяемых полей настраивается через `REQUIRED_VARS`.

## Запуск в локальном режиме

```bash
cd Task2Advanced/envs/dev
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
terraform init \
  -backend-config="bucket=${STATE_BUCKET}" \
  -backend-config="endpoint=${S3_ENDPOINT}" \
  -backend-config="region=${AWS_REGION}" \
  -backend-config="dynamodb_table=${LOCK_TABLE}" \
  -backend-config="skip_credentials_validation=true" \
  -backend-config="skip_region_validation=true" \
  -backend-config="skip_metadata_api_check=true" \
  -backend-config="force_path_style=true"
terraform plan -var-file=terraform.tfvars
terraform apply -var-file=terraform.tfvars
```

## Безопасность и отказоустойчивость

- **Разделение сред:** Каждое окружение изолировано на уровне state-файлов.
- **Контроль изменений:** Использование GitHub Environments позволяет внедрить обязательное подтверждение правок для продуктивной среды.
- **Защита данных:** Состояние в S3 защищено шифрованием и версионированием, а блокировки предотвращают порчу данных при одновременном запуске.
- **Статический анализ:** Регулярные проверки через `tfsec` и `Checkov` минимизируют риск появления уязвимостей в инфраструктуре.

## Диагностика

- При обновлении параметров бэкенда используйте `scripts/setup-backend.sh` для корректного переподключения.
- Скрипт `validate-secrets.sh` мгновенно подсветит недостающие учетные данные.
- Логи GitHub Actions сохраняют артефакты с результатами `plan`, что позволяет детально изучить изменения перед их фиксацией.