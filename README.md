# Система алертинга для Булочной №17

Домашнее задание по курсу «Observability: мониторинг, логирование, трассировка».

Тема: Настройка алертинга — маршрутизация алертов в разные каналы оповещений.

## Контекст

Ночью база данных зависла на 17 минут. Утром кухня получила заказы
с задержкой. Два ресторана отменили поставки.

Все спрашивали: «Почему никто не предупредил?»

Потому что мониторинг смотрел, но молчал. Alertmanager был установлен,
но алерты никуда не отправлялись. Наблюдение без реакции — это просто
графики. Алертинг превращает данные в действия.

## Задача

1. Настроить Alertmanager на отправку алертов в каналы оповещений
2. Создать набор алертов с различными Severity (warning и critical)
3. Маршрутизировать critical в один канал, warning в другой

## Решение

Настроен Alertmanager с маршрутизацией по severity:

- Critical алерты -> Telegram (мгновенное уведомление в чат дежурного)
- Warning алерты -> Email (менее срочные уведомления команде)
- Default receiver для алертов без severity

### Архитектура

    Prometheus -> Alertmanager -> Route Tree -> Receivers -> Каналы оповещений

Alertmanager:

- Группирует связанные алерты
- Применяет inhibit rules (подавление дубликатов)
- Маршрутизирует по severity в разные каналы
- Отправляет уведомления о восстановлении (send_resolved)

## Структура репозитория

    .
    ├── GAP-1/
    │   ├── alertmanager.yml        # Конфигурация Alertmanager
    │   ├── alert.rules.yml         # Правила алертов
    │   ├── prometheus.yml          # Конфигурация Prometheus
    │   ├── prometheus-star.yml     # Prometheus со звёздочкой
    │   ├── victoriametrics.conf    # Конфигурация хранилища
    │   └── blackbox.yml            # Модули Blackbox Exporter
    ├── nginx/
    │   ├── wordpress.conf
    │   └── metrics-gateway.conf
    ├── php-fpm/
    │   └── zz-status.conf
    ├── db/
    │   └── init.sh
    ├── docker-compose.yml
    ├── .gitignore
    └── README.md

## Конфигурация Alertmanager

Файл: GAP-1/alertmanager.yml

### Глобальные настройки

    global:
      resolve_timeout: 5m
      smtp_smarthost: 'smtp.example.com:587'
      smtp_from: 'alertmanager@bakery17.local'
      smtp_auth_username: 'alertmanager@bakery17.local'
      smtp_auth_password: 'CHANGE_ME_SMTP_PASSWORD'

### Маршрутизация алертов

    route:
      group_by: ['alertname', 'severity', 'instance']
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
      receiver: 'default-notifications'
      routes:
        - match:
            severity: critical
          receiver: 'critical-alerts'
          continue: false
        - match:
            severity: warning
          receiver: 'warning-alerts'
          continue: false

Ключевые параметры маршрутизации:

| Параметр          | Значение | Описание                                   |
|-------------------|----------|--------------------------------------------|
| group_by          | alertname, severity, instance | Группировка связанных алертов |
| group_wait        | 30s      | Ожидание перед первой отправкой группы     |
| group_interval    | 5m       | Интервал между отправками новых алертов    |
| repeat_interval   | 4h       | Интервал повторных уведомлений             |
| receiver          | default-notifications | Fallback для алертов без severity |

### Receivers

| Receiver              | Назначение             | Канал оповещения  |
|-----------------------|------------------------|-------------------|
| default-notifications | Fallback               | Webhook           |
| critical-alerts       | severity: critical     | Telegram          |
| warning-alerts        | severity: warning      | Email             |

#### Critical alerts -> Telegram

    receivers:
      - name: 'critical-alerts'
        telegram_configs:
          - bot_token: 'CHANGE_ME_TELEGRAM_BOT_TOKEN'
            chat_id: -1001234567890
            parse_mode: 'HTML'
            send_resolved: true
            message: |
              🔴 <b>CRITICAL ALERT</b>
              <b>Alert:</b> {{ .CommonLabels.alertname }}
              <b>Severity:</b> {{ .CommonLabels.severity }}
              <b>Instance:</b> {{ .CommonLabels.instance }}
              <b>Description:</b> {{ .CommonAnnotations.description }}
              <b>Starts At:</b> {{ .StartsAt.Format "2006-01-02 15:04:05" }}

#### Warning alerts -> Email

    receivers:
      - name: 'warning-alerts'
        email_configs:
          - to: 'team@bakery17.local'
            send_resolved: true
            headers:
              subject: '[{{ .Status | toUpper }}] {{ .CommonLabels.alertname }}'

### Inhibit Rules

    inhibit_rules:
      - source_match:
          severity: 'critical'
        target_match:
          severity: 'warning'
        equal: ['alertname', 'instance']

Правило подавления: если есть critical алерт, подавляем warning
для того же alertname и instance. Это предотвращает дублирование
уведомлений — если сервис полностью недоступен (critical), нет смысла
отправлять warning о высокой нагрузке на тот же сервис.

## Набор алертов

Файл: GAP-1/alert.rules.yml

### Critical алерты (мгновенное уведомление)

| Алерт              | Условие                | For  | Описание                              |
|--------------------|------------------------|------|---------------------------------------|
| TargetDown         | up == 0                | 1m   | Target недоступен                     |
| HTTPProbeFailed    | probe_success == 0     | 1m   | Blackbox probe не проходит            |
| MySQLDown          | mysql_up == 0          | 1m   | MySQL/MariaDB недоступна              |
| PHPFPMDown         | phpfpm_up == 0         | 1m   | PHP-FPM недоступен                    |
| NginxDown          | nginx_up == 0          | 1m   | Nginx недоступен                      |

Пример critical алерта:

    - alert: MySQLDown
      expr: mysql_up == 0
      for: 1m
      labels:
        severity: critical
      annotations:
        summary: "MySQL/MariaDB is down"
        description: "mysqld_exporter сообщает, что база данных недоступна более 1 минуты."

### Warning алерты (менее срочные уведомления)

| Алерт                | Условие                                | For  | Описание                    |
|----------------------|----------------------------------------|------|-----------------------------|
| HighNodeCPU          | CPU > 80%                              | 5m   | Высокая загрузка CPU        |
| LowRootDiskSpace     | Свободно < 15% на /                    | 5m   | Мало места на диске         |
| HighMemoryUsage      | Память > 85%                           | 5m   | Высокое использование памяти|
| SlowHTTPRequests     | 95-й перцентиль > 2s                   | 5m   | Медленные HTTP запросы      |
| HighPHPFPMProcesses  | Активных процессов > 50                | 5m   | Много PHP-FPM процессов     |
| MySQLSlowQueries     | Медленных запросов > 0.1/s             | 5m   | Медленные MySQL запросы     |
| HighLoadAverage      | Load average на ядро > 0.8             | 5m   | Высокая нагрузка            |

Пример warning алерта:

    - alert: HighNodeCPU
      expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "High CPU usage on {{ $labels.instance }}"
        description: "Загрузка CPU выше 80% более 5 минут."

## Настройка Telegram для critical алертов

### Шаг 1. Создать бота

1. Открыть Telegram, найти @BotFather
2. Отправить команду /newbot
3. Придумать имя и username для бота
4. Получить bot_token вида: 123456789:ABCdefGHIjklMNOpqrSTUvwxYZ

### Шаг 2. Добавить бота в чат

1. Создать чат для critical алертов (например, "Bakery17 Critical")
2. Добавить бота в чат как участника
3. Дать боту права на отправку сообщений

### Шаг 3. Узнать chat_id

Для групп chat_id начинается с -100. Узнать можно:

1. Добавить бота в чат
2. Отправить любое сообщение в чат
3. Выполнить запрос:

        curl https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates

4. Найти в ответе поле chat.id

Или использовать бота @userinfobot для личных чатов.

### Шаг 4. Добавить в конфигурацию

В GAP-1/alertmanager.yml заменить placeholder'ы:

    telegram_configs:
      - bot_token: '123456789:ABCdefGHIjklMNOpqrSTUvwxYZ'
        chat_id: -1001234567890
        parse_mode: 'HTML'
        send_resolved: true

### Шаг 5. Перезапустить Alertmanager

    docker compose --profile star restart alertmanager

## Настройка Email для warning алертов

### Шаг 1. Получить SMTP настройки

Для отправки email нужны настройки SMTP сервера:

| Провайдер     | SMTP Host              | Порт |
|---------------|------------------------|------|
| Gmail         | smtp.gmail.com         | 587  |
| Yandex        | smtp.yandex.ru         | 587  |
| Mail.ru       | smtp.mail.ru           | 587  |
| Собственный   | mail.bakery17.local    | 587  |

### Шаг 2. Вставить в конфигурацию

В GAP-1/alertmanager.yml:

    global:
      smtp_smarthost: 'smtp.yandex.ru:587'
      smtp_from: 'alertmanager@bakery17.local'
      smtp_auth_username: 'alertmanager@bakery17.local'
      smtp_auth_password: 'CHANGE_ME_SMTP_PASSWORD'

    receivers:
      - name: 'warning-alerts'
        email_configs:
          - to: 'team@bakery17.local'
            send_resolved: true

### Шаг 3. Перезапустить Alertmanager

    docker compose --profile star restart alertmanager

## Проверка работоспособности

### 1. Проверка статуса Alertmanager

Через SSH tunnel:

    ssh -L 9093:localhost:9093 user@vm-ip

Открыть в браузере:

    http://localhost:9093/#/status

Должно быть видно:

- Config: загружен
- Route tree: с маршрутизацией по severity
- Receivers: 3 штуки (default-notifications, critical-alerts, warning-alerts)

### 2. Проверка синтаксиса конфигурации

    docker compose --profile star exec alertmanager \
      amtool check-config /etc/alertmanager/alertmanager.yml

Ожидаемый вывод:

    Checking '/etc/alertmanager/alertmanager.yml'  SUCCESS
    Found:
     - global config
     - route
     - inhibit rules
     - 3 receivers

### 3. Проверка активных алертов

    http://localhost:9093/#/alerts

Пока нет проблем, список должен быть пустым.

### 4. Тестовый алерт (critical)

Остановить БД на время:

    docker compose --profile star stop db

Через 1 минуту должен появиться алерт MySQLDown с severity=critical.
В Telegram должно прийти сообщение вида:

    🔴 CRITICAL ALERT
    Alert: MySQLDown
    Severity: critical
    Instance: mysqld-exporter:9104
    Description: mysqld_exporter сообщает, что база данных недоступна более 1 минуты.

Запустить БД обратно:

    docker compose --profile star start db

Через несколько минут алерт должен исчезнуть, и в Telegram придёт
уведомление о восстановлении (RESOLVED).

### 5. Тестовый алерт (warning)

Для проверки warning алертов можно искусственно создать нагрузку:

    docker compose --profile star exec db \
      mysql -uroot -p"${MYSQL_ROOT_PASSWORD}" -e "SELECT SLEEP(10)"

Или дождаться естественного предупреждения (например, HighNodeCPU
при нагрузке на VM).

### 6. Проверка через amtool

Отправить тестовый алерт вручную:

    docker compose --profile star exec alertmanager amtool alert add test-alert \
      alertname="TestAlert" severity="critical" instance="test-instance" \
      --annotation=summary="Test alert" \
      --annotation=description="This is a test alert"

Проверить, что алерт появился в UI и ушёл в Telegram.

Удалить тестовый алерт:

    docker compose --profile star exec alertmanager amtool alert silence add \
      alertname="TestAlert" --duration=5m

## PromQL запросы для проверки

Проверить активные алерты:

    ALERTS{alertstate="firing"}

Количество алертов по severity:

    count(ALERTS{alertstate="firing"}) by (severity)

Все алерты с severity=critical:

    ALERTS{alertstate="firing", severity="critical"}

## Что даёт системе алертинг

1. Мгновенное уведомление о критических проблемах (Telegram)
2. Менее срочные уведомления команде (Email)
3. Разделение алертов по срочности (critical vs warning)
4. Группировка связанных алертов
5. Подавление зависимых алертов (inhibit rules)
6. Автоматическое уведомление о восстановлении (send_resolved)
7. Интеграция с существующими каналами коммуникации команды

Теперь при ночном инциденте дежурный получит уведомление в Telegram
в течение 30 секунд после возникновения проблемы, а команда получит
email с warning алертами о менее критичных проблемах.

## Технологии

- Docker, Docker Compose
- Prometheus, Alertmanager (с маршрутизацией по severity)
- VictoriaMetrics (долговременное хранилище)
- Telegram Bot API (critical алерты)
- SMTP (warning алерты)
- Node Exporter, Blackbox Exporter, Nginx Exporter, PHP-FPM Exporter, MySQLD Exporter
- WordPress, nginx, PHP-FPM, MariaDB
- OpenSSL, htpasswd

## Запуск стека

1. Создать .env с паролями:

        MYSQL_ROOT_PASSWORD=$(openssl rand -hex 16)
        MYSQL_DATABASE=wordpress
        MYSQL_USER=wordpress
        MYSQL_PASSWORD=$(openssl rand -hex 16)
        MYSQL_EXPORTER_USER=exporter
        MYSQL_EXPORTER_PASSWORD=$(openssl rand -hex 16)
        METRICS_USER=prometheus
        METRICS_PASSWORD=$(openssl rand -hex 16)

2. Настроить Telegram в GAP-1/alertmanager.yml (заменить placeholder'ы)

3. Настроить SMTP в GAP-1/alertmanager.yml (заменить placeholder'ы)

4. Запустить стек:

        docker compose --profile star up -d

5. Проверить Alertmanager UI:

        http://localhost:9093
