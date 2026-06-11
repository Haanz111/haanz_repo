
- [[#01. Контекст|01. Контекст]]
	- [[#01. Контекст#Рассматриваемые процессы|Рассматриваемые процессы]]
- [[#02. Архитектура инсталлятора|02. Архитектура инсталлятора]]
	- [[#02. Архитектура инсталлятора#Компоненты инсталлятора:|Компоненты инсталлятора:]]
- [[#03. Day-1. Процесс установки|03. Day-1. Процесс установки]]
	- [[#03. Day-1. Процесс установки#Поток установки (Day-1) — детализировано|Поток установки (Day-1) — детализировано]]
	- [[#03. Day-1. Процесс установки#Описание фаз установки|Описание фаз установки]]
	- [[#03. Day-1. Процесс установки#Сводка ответственности по фазам|Сводка ответственности по фазам]]
- [[#04. Day-2. Эксплуатация платформы после установки|04. Day-2. Эксплуатация платформы после установки]]
	- [[#04. Day-2. Эксплуатация платформы после установки#Ключевой принцип: Undercloud остаётся живым|Ключевой принцип: Undercloud остаётся живым]]
	- [[#04. Day-2. Эксплуатация платформы после установки#Сценарии Day-2|Сценарии Day-2]]
	- [[#04. Day-2. Эксплуатация платформы после установки#Архитектура Day-2 контура|Архитектура Day-2 контура]]
	- [[#04. Day-2. Эксплуатация платформы после установки#Что это означает для вашей команды (организационно)|Что это означает для вашей команды (организационно)]]
	- [[#04. Day-2. Эксплуатация платформы после установки#5.1 Концепция Undercloud, Overcloud|5.1 Концепция Undercloud, Overcloud]]
	- [[#04. Day-2. Эксплуатация платформы после установки#5.2 Структура инсталлятора.  Infra, Platform|5.2 Структура инсталлятора.  Infra, Platform]]
	- [[#04. Day-2. Эксплуатация платформы после установки#5.3 Контракт c командами разработки|5.3 Контракт c командами разработки]]
	- [[#04. Day-2. Эксплуатация платформы после установки#5.4 Сохранение точки фиксации - State|5.4 Сохранение точки фиксации - State]]
	- [[#04. Day-2. Эксплуатация платформы после установки#5.5 PROVISIONING-сервисы (сервисы подготовки инфраструктуры)|5.5 PROVISIONING-сервисы (сервисы подготовки инфраструктуры)]]

# 01. Контекст


Наша команда разрабатывает и поставляет PaaS-платформу для развёртывания в гибридных средах крупных заказчиков.  
Платформа состоит из модулей, поставляемых внешними командами, и устанавливается как в онлайн, так и в полностью изолированные (air-gapped) контуры.

Потребности:

- Модульность, гибкая сборка из независимых компонентов
- Инсталляция в offline (air-gapped) средах
- Идемпотентность и воспроизводимость всех действий
- Возможность управления жизненным циклом платформы (Day-2): upgrade, scale, patch, backup/restore
- Возможность работать как с bare-metal, так и c VM-инфраструктурами
- Требования к совместимости версий и откатам на уровне релиза платформы

## Рассматриваемые процессы

**Day-1 (initial install):**

- Инсталлятор поэтапно проводит: подготовку, провижнинг undercloud, фабрикацию target-nodes, bootstrap overcloud, staged deployment модулей и финальную валидацию.

**Day-2 (operation, upgrade):**

- Новый bundle загружается на undercloud, engine вычисляет delta, производит резервное копирование, применяет обновления по waves со strategy из модульных manifest, сохраняет checkpoint’ы.
- Возможен автоматический rollback к последнему валидному checkpoint’у.
- Ролевые сценарии: adding/removing nodes, patching, restore, incident-reconciliation через тот же движок.



# 02. Архитектура инсталлятора


**Выбранная модель:**  
`Undercloud` (управляющий контур, установщик, registry, state store) и `Overcloud` (собственно PaaS-платформа и рабочие нагрузки заказчика).

```mermaid
flowchart LR
    A["Оператор CLI<br>(входная точка)"]
    B["Undercloud<br><br>- Infra-Installer<br>- Platform-Installer<br>- Provisioning-сервисы<br>- Registry<br>- State Store"]
    C["Overcloud<br><br>- Control Plane<br>- Worker Nodes<br>- Platform Mods<br>- Workloads"]

    A --> B --> C
```

Подробнее смотри в разделе [[5.1 Концепция Undercloud, Overcloud|5.1 Концепция Undercloud, Overcloud]]

## Компоненты инсталлятора:

1. **Infra-Installer**
    - Запускается из CLI на bootstrap-узле и отвечает за установку самого Undercloud.
    - Выполняется однократно (Day-1): выполняет preflight bootstrap-узла, разворачивает Registry, State Store, Provisioning-сервисы, Platform-Installer, производит инициализацию PKI/CA, после чего фиксирует checkpoint `undercloud_ready`.
    - Не занимается провижнингом узлов overcloud, не знает о модулях платформы и не участвует в Day-2 операциях.

2. **Platform-Installer**
    - Центральный управляющий сервис на undercloud (как отдельный бинарь/под).
    - Отвечает за parsing manifest-ов, построение плана установки, execution/rollback logic, сохранение текущего состояния (state).
    - Сценарии установки включают provisioning, staged deployment, postflight, health-checks.
    - Выполняется многократно: как при первоначальной установке Overcloud (Day-1), так и при всех последующих Day-2 операциях (upgrade, scale, patch).
    - Подробнее про разграничение Infra / Platform Installer смотри в разделе [[5.2 Структура инсталлятора.  Infra, Platform]]
      
3. **Provisioning-сервисы**
	- Абстракция средств раскатки инфраструктуры: PXE/IPMI/DHCP/TFTP (для bare-metal), плагины для гипервизоров/cloud.
	- Подготовка серверов до требуемого состояния (ОС, containerd, сеть, регистрирование в inventory)
	  
	- Подробнее смотри в разделе [[5.5 PROVISIONING-сервисы (сервисы подготовки инфраструктуры)|5.5 PROVISIONING-сервисы (сервисы подготовки инфраструктуры)]]

4. **State Store**    
    - Центральный реестр состояния, хранящий в структурированном виде точки фиксации (checkpoints) важных этапов инсталляции, состав и версии модулей, параметры топологии.
    - При каждом значимом действии Platform-Installer пишет checkpoint с деталями и артефактами, что обеспечивает идемпотентность, быстрый recovery, rollbacks и поддержание Day-2-операций.
    - State Store защищён резервным копированием
      
5. **Встроенный Pull-through Registry**    
    - Для air-gapped среды — bundled OCI registry, загружающий необходимый набор артефактов (образов, charts, бинарей) локально.
    - Для онлайн — поддержка внешних/зеркальных registry
      
6. **Контракт модулей (module-manifest)**    
    - Каждый модуль описывает зависимости, preflight-/health-/upgrade-/rollback-хуки, допустимые сценарии обновления и отката.
      
7. **Day-2 Control Loop**    
    - Undercloud соотносит желаемое состояние (manifestы + topology.yaml) и реальное (state + факт), обнаруживает дрейф, может выполнять auto-heal, scale, trigger’ить rolling-upgrade, откаты, контролировать patch/hotfix delivery.
    - Обновления платформы/модулей инициируются оператором путём загрузки нового bundle и применения через Platform-Installer.


```mermaid
flowchart TB
    subgraph Bootstrap["Bootstrap Node"]
        A0["Infra-Installer<br>(разворачивает Undercloud)"]
    end

    subgraph Undercloud
      direction TB
      A1["CLI/TUI<br>(Installer Entry Point)"]
      A2["Platform-Installer<br>(Orchestration, Reconcile, State Manager)"]
      A3["Provisioning-сервисы<br>(DHCP, PXE, Inventory, Provider)"]
      A4["State Store<br>(BD/etcd/file/ConfigMap)"]
      A5["Registry<br>(OCI images/charts)"]
    end

    subgraph Overcloud
      direction TB
      B1["Control Plane<br>(API, etcd, scheduler)"]
      B2["Worker Nodes<br>(нагрузка)"]
      B3["Platform Modules<br>(module-manifests)"]
      B4["Customer Workloads<br>(приложения)"]
    end

    A0 -->|"Устанавливает"| A1
    A0 -->|"Устанавливает"| A2
    A0 -->|"Устанавливает"| A3
    A0 -->|"Устанавливает"| A4
    A0 -->|"Устанавливает"| A5
    A1-->A2
    A2-->|Orchestrates|A3
    A2-->|Reads/Writes|A4
    A2-->|Delivers Images|A5
    A2-->|Deploys|B1
    B1-->|Manages|B2
    B1-->|Deploys Modules|B3
    B2-->|Runs|B4
    A5-->|Provides Artifacts|B1
    A5-->|Provides Artifacts|B3
```



# 03. Day-1. Процесс установки

## Поток установки (Day-1) — детализировано


```
1. Распаковка bundle
        ↓
2. Preflight bootstrap-узла: ОС, ресурсы, права, зависимости
        ↓
3. Валидация undercloud-части topology.yaml
        ↓
4. Подъём встроенного registry (offline) / проверка внешнего
        ↓
5. Установка State Store, Provisioning-сервисов, Platform-Installer
        ↓
6. PKI/CA bootstrap, health-check Undercloud → checkpoint undercloud_ready
        ↓
7. Проверка инвентаря узлов overcloud (Platform-Installer)
        ↓
8. Resolve зависимостей модулей (граф) → план установки
        ↓
9. Поэтапная установка компонентов (с фиксацией state)
        ↓
10. Postflight: health-checks, smoke-тесты
        ↓
11. Отчёт об установке + сохранение state для upgrade/rollback
```



```mermaid
flowchart LR
    subgraph Phases["📋 Этапы установки"]
        direction LR
        P0["Phase 0: Подготовка<br>(Infra-Installer: bundle unpack,<br>preflight, validation undercloud)"] --> P1["Phase 1: Undercloud<br>(Infra-Installer: registry,<br>state, provisioning, pki)"] --> P2["Phase 2: Provisioning<br>(Platform-Installer)"] --> P3["Phase 3: Control Plane<br>(Platform-Installer)"] --> P4["Phase 4: Modules<br>(Platform-Installer)"] --> P5["Phase 5: Validation<br>(Platform-Installer)"]
    end

    subgraph Checkpoints["📍 Точки фиксации"]
        direction LR
        C1["📌 undercloud_ready"] --> C2["📌 nodes_provisioned"] --> C3["📌 overcloud_control_ready"] --> C4["📌 platform_modules_ready"]
    end

    P1 -.-> C1
    P2 -.-> C2
    P3 -.-> C3
    P4 -.-> C4
```

---

## Описание фаз установки

### Фаза 0. Подготовка к установке (Infra-Installer)

Infra-Installer на bootstrap-узле выполняет начальные подготовительные действия:

- Распаковка инсталляционного bundle на bootstrap-узел.
- Проверка контрольных сумм и подписи артефактов.
- Preflight-проверка bootstrap-узла: ОС, CPU/RAM/Disk, доступность портов, базовые зависимости.
- Валидация undercloud-части `topology.yaml` (без привязки к узлам overcloud).

> ⚠️ Полная валидация топологии всех узлов overcloud, загрузка инвентаря целевых узлов и генерация `config.yaml` платформы выполняются позже — на этапе работы **Platform-Installer** (Фаза 2–5).

_Артефакты фазы:_

- bundle (распакован и проверен)
- undercloud-часть topology.yaml (валидирована)

---

### Фаза 1. Развёртывание Undercloud (Infra-Installer)

Infra-Installer продолжает работу, разворачивая сам Undercloud:

- Preflight на bootstrap-узле (ОС, права, диск, сеть) — повторно, если требуется.
- Развёртывание и инициализация undercloud-компонентов:
    - **Registry**: развёртывание локального OCI registry, загрузка образов и артефактов из bundle.
    - **State Store**: подготовка хранилища состояния (файл, etcd, ConfigMap).
    - **Provisioning-сервисы**: запуск сервисов инвентаризации, IPAM, PXE/DHCP, если требуется (bare metal).
    - **Platform-Installer**: установка самого Platform-Installer как сервиса/пода.
    - **PKI/CA**: генерация корневого сертификата, первичных секретов для дальнейшей работы компонентов.
- Health-check всех сервисов undercloud.
- Checkpoint: `undercloud_ready`.

_После этой фазы откат возможен с чистого bootstrap-узла. Infra-Installer завершает свою работу._

> Infra-Installer не знает о модулях платформы, не управляет провижнингом overcloud и не участвует в Day-2 операциях.

---

### Фаза 2. Provisioning (развёртывание) узлов Overcloud (Platform-Installer)

Platform-Installer (уже установленный на Undercloud) начинает работу:

- Discovery/introspection узлов overcloud: bare-metal — через provisioning-сервисы, VM/cloud — через провайдер-plugin.
- Настройка каждого узла:
    - PXE-boot или запуск VM из шаблона.
    - Разметка дисков, развёртывание базовой ОС.
    - Установка container runtime (например, containerd).
    - Конфигурация сети, вязка к VLAN, MTU, bonding.
    - Раскатка PKI/CA, конфигов, inventory-регистрация узлов.
- Проверки готовности узлов к работе (по ролям).
- Checkpoint: `nodes_provisioned`.

_Provisioning может повторяться/возобновляться для устранения частичных неудач (рабочих/контрольных/сторидж-узлов)._

---

### Фаза 3. Развёртывание Overcloud Control Plane (Platform-Installer)

- Установка основных кластерных компонентов (пример для Kubernetes-платформы):
    - инициализация etcd/БД и quorum.
    - установка API-сервера, control-plane-компонентов.
    - настройка ingress, базового сетевого и storage-стека (CNI, CSI).
    - развёртывание критических системных сервисов (доступность DNS, monitoring, secrets и др.).
    - подключение к локальному registry undercloud.
- Подтверждение работоспособности (health-check) control plane — контроль кворума, аутентификации, сеть, базовые endpoint.
- Checkpoint: `overcloud_control_ready`.

_В случае сбоя — rollback к этой точке, диагностика только control-plane._

---

### Фаза 4. Установка платформенных модулей (Platform-Installer)

- **Построение графа зависимостей модулей**: Platform-Installer парсит манифесты, формирует waves зависимостей.
- Deploy waves:
    1. Базовые сервисы: БД, кэши, очереди (Postgres, Redis и т.д.).
    2. Системные платформенные компоненты (identity, monitoring, API-gateway и др.).
    3. Сервисы команд разработки + интеграционные аддоны.
    4. UI/порталы, публичные endpoint.
- На каждом wave:
    - Preflight-проверки для каждого модуля (условия запуска, зависимости).
    - Установка артефактов: Helm, kubectl, custom actions согласно манифесту.
    - Health-check и функциональная валидация endpoint после развёртывания.
    - Checkpoint успеха каждого шага (имя модуля, время, версия).
- Все модули проходят через единый workflow: preflight → install/apply → health-check → commit checkpoint. Отчёт фиксируется в State.

Подробнее о манифесте компонент смотри в разделе [[5.3 Контракт c командами разработки]]

---

### Фаза 5. Финализация (Validation & Handover) (Platform-Installer)

- Финальные smoke-тесты: end-to-end упражнения для платформы (например, деплой тестового приложения).
- Проверка интеграций между модулями (service binding, ingress, SSO).
- Автоматизированный отчёт по всем фазам, версиям и меткам времени (для приёмки заказчиком).
- Сохранение финального состояния, генерируется комплект документации, kube/config, инструкции по day-2, инструкции для локальных операторов.

---

## Сводка ответственности по фазам

| Фаза | Название | Исполнитель |
|------|----------|-------------|
| Фаза 0 | Подготовка | Infra-Installer |
| Фаза 1 | Развёртывание Undercloud | Infra-Installer |
| Фаза 2 | Provisioning узлов Overcloud | Platform-Installer |
| Фаза 3 | Развёртывание Control Plane | Platform-Installer |
| Фаза 4 | Установка платформенных модулей | Platform-Installer |
| Фаза 5 | Финализация (Validation & Handover) | Platform-Installer |



# 04. Day-2. Эксплуатация платформы после установки


**Day-0** — проектирование, **Day-1** — установка (то, что разбирали выше), **Day-2** — всё, что происходит на протяжении жизни платформы у заказчика: обновления, масштабирование, патчи, мониторинг, восстановление.

Для вашего контекста это критично: вы поставляете дистрибутивы, а заказчик **живёт с платформой годами** и должен иметь возможность её обновлять и обслуживать.

---

## Ключевой принцип: Undercloud остаётся живым

```
Day-1: Undercloud развернул Overcloud → передача заказчику
                          │
                          ▼
Day-2: Undercloud НЕ удаляется, становится control-plane эксплуатации
       ├── хранит актуальный State платформы
       ├── хранит registry артефактов
       ├── принимает новые bundle и выполняет upgrade (Platform-Installer)
       └── управляет scale / heal / backup (Platform-Installer)
```

> Без живого Undercloud каждое обновление превращалось бы в «переустановку». Поэтому Undercloud — это **постоянный пункт управления жизненным циклом**.


```mermaid
flowchart TB
    subgraph Undercloud[Undercloud]
      direction TB
      A1["State Store"]
      A2["Platform-Installer<br>(upgrade, patch, scale, restore)"]
      A3["Registry"]
      A4["Provisioning Services"]
      A5["Observability/Backup<br>(and runbook)"]
    end

    subgraph Overcloud[Overcloud]
      direction TB
      B1["Control Plane"]
      B2["Platform Modules"]
    end

    subgraph Operator
      O1["Загрузка нового bundle<br>(Upgrade/Scale/Hotfix)"]
    end

    O1-->|Bundle|A2
    A2-->|Reads/Writes|A1
    A2-->|Pushes Images|A3
    A2-->|Manages|A4
    A2-->|Upgrades/Scales|B1
    A2-->|Upgrades Modules|B2
    A5-->|Insight/Alert|A2
    B1-->|Exports Observability|A5
    A2-->|Triggers Backup/Restore|A5
```


---

## Сценарии Day-2

### Сценарий 1. Upgrade платформы (обновление версии)

Самый важный сценарий для вас как поставщика.

```
1. Заказчик получает новый bundle (vX.Y.Z) от вашей команды
        ↓
2. Загрузка bundle на Undercloud
        ├─ проверка подписи и checksums
        └─ загрузка новых образов в registry
        ↓
3. PRE-UPGRADE проверки (Platform-Installer)
        ├─ совместимость версий (matrix: с какой на какую можно)
        ├─ префлайт ресурсов
        └─ проверка целостности текущего state
        ↓
4. PLAN: Platform-Installer сравнивает state(текущий) vs bundle(целевой)
        └─ вычисляет дельту: какие модули обновить, в каком порядке
        ↓
5. BACKUP перед обновлением (БД, etcd, конфиги, state)
        ↓
6. Поэтапное обновление (rolling, по waves зависимостей)
        ├─ обновление control plane (по одному узлу, без потери кворума)
        ├─ обновление модулей (canary → проверка → остальные)
        └─ healthcheck после каждого шага
        ↓
7. POST-UPGRADE валидация (smoke-тесты)
        ↓
8. COMMIT нового state / либо ROLLBACK при сбое (Platform-Installer)
```

Подробнее про работу с state компонент смотри [[5.4 Сохранение точки фиксации - State]]


> **Примечание по Upgrade Undercloud (согласно ADR):**  
> Upgrade Undercloud (редко, но бывает) выполняет **Infra-Installer**, предварительно создав backup состояния модулей через Platform-Installer.


```mermaid
sequenceDiagram
    participant Operator
    participant Undercloud
    participant Overcloud

    Operator->>Undercloud: Загружает новый bundle
    Undercloud->>Undercloud: Platform-Installer анализирует дельту (state vs bundle)
    Undercloud->>Undercloud: Backup state и данных
    Undercloud->>Overcloud: Поэтапное обновление (modules, control plane)
    Undercloud->>Undercloud: Проверка каждого этапа, запись checkpoints
    Undercloud-->>Operator: Success/Failure report
    alt Ошибка
        Undercloud->>Undercloud: Rollback к предыдущему checkpoint (Platform-Installer)
        Undercloud-->>Operator: Rollback report
    end
```

**Стратегии обновления, которые стоит заложить:**

|Стратегия|Когда|
|---|---|
|**Rolling**|Стандарт для stateless-компонентов, без простоя|
|**Canary**|Обновить 1 инстанс → проверить → раскатать остальные|
|**Blue-Green**|Критичные обновления, мгновенный откат переключением|
|**In-place**|Для stateful (БД) — с осторожностью и бэкапом|

**Контракт с командами разработки для Day-2:**

```yaml
# в module-manifest добавляются upgrade-правила
upgrade:
  from_versions: [">=2.2.0 <2.3.0"]   # с каких версий можно обновлять
  pre_upgrade_hook: ./hooks/pre.sh    # миграции БД и т.п.
  post_upgrade_hook: ./hooks/post.sh
  strategy: rolling
  irreversible: false                  # можно ли откатить
```

---

### Сценарий 2. Scaling (масштабирование)

```
ДОБАВЛЕНИЕ узла:
1. Оператор меняет topology.yaml (+ wrk-04)
        ↓
2. Provisioning-сервисы подготавливают новый узел (PXE/VM)
        ↓
3. Platform-Installer добавляет узел в Overcloud, балансирует нагрузку
        ↓
4. Обновление state

УДАЛЕНИЕ узла:
1. Cordon + drain (миграция нагрузок)
        ↓
2. Вывод из кластера (Platform-Installer)
        ↓
3. Освобождение ресурсов в Provisioning + state
```

Масштабирование бывает: **узлов** (инфраструктура) и **реплик модулей** (нагрузка).

---

### Сценарий 3. Patching (патчи безопасности)

```
ОС-патчи узлов:
  rolling: cordon → drain → patch → reboot → uncordon → next node
  
Патчи компонентов платформы:
  hot-patch образа без полного upgrade версии (hotfix-bundle) — через Platform-Installer
  
CVE-реагирование:
  ваша команда → hotfix-bundle → заказчик применяет точечно (Platform-Installer)
```

> Стоит выделить **облегчённый hotfix-bundle** (только изменённый компонент), отдельно от полного релиза.

---

### Сценарий 4. Backup & Restore

```
BACKUP (по расписанию + перед каждым upgrade):
  ├─ etcd / БД control plane
  ├─ состояние модулей (БД сервисов)
  ├─ секреты / PKI
  ├─ конфигурации
  └─ State Store Undercloud
       → в объектное хранилище (S3-совместимое, с шифрованием)

RESTORE (Platform-Installer):
  ├─ восстановление control plane
  ├─ восстановление данных модулей
  └─ сверка с state → reconcile
```

> **Тест восстановления обязателен** — бэкап без проверенного restore не существует.

---

### Сценарий 5. Self-healing & Reconciliation

```
Undercloud периодически (reconcile loop через Platform-Installer):
  сравнивает желаемое состояние (state) vs фактическое
        ↓
  обнаруживает дрейф (узел упал, под не поднялся, конфиг изменён вручную)
        ↓
  автоматически восстанавливает ИЛИ алертит оператору
```

Это GitOps-подход применительно к платформе: state = источник истины.

---

### Сценарий 6. Observability (наблюдаемость)

Day-2 невозможен без видимости. Минимум:

|Слой|Что собираем|
|---|---|
|**Метрики**|Prometheus: ресурсы, состояние компонентов, SLI|
|**Логи**|Централизованный сбор (Loki/ELK)|
|**Трейсы**|Распределённая трассировка между модулями|
|**Алерты**|Правила на деградацию, предиктивные алерты|
|**Health-dashboard**|Единая картина состояния платформы для оператора|

---

## Архитектура Day-2 контура

```
┌─────────────────────────────────────────────────────────┐
│  UNDERCLOUD (Day-2 Control Plane)                         │
│                                                           │
│  ┌──────────────┐  ┌─────────────┐  ┌────────────────┐   │
│  │ Platform-    │  │ State Store  │  │ Registry       │   │
│  │ Installer    │  │ (источник    │  │ (артефакты,    │   │
│  │ (upgrade/    │  │  истины)     │  │  bundles)      │   │
│  │  scale/heal) │  └─────────────┘  └────────────────┘   │
│  └──────┬───────┘                                         │
│         │           ┌─────────────┐  ┌────────────────┐  │
│  ┌──────▼───────┐   │ Backup       │  │ Observability  │  │
│  │ Reconcile    │   │ Controller   │  │ Stack          │  │
│  │ Loop         │   └─────────────┘  └────────────────┘  │
│  └──────┬───────┘                                         │
└─────────┼─────────────────────────────────────────────────┘
          │ управляет жизненным циклом (Platform-Installer)
          ▼
┌─────────────────────────────────────────────────────────┐
│  OVERCLOUD (рабочая платформа заказчика)                  │
└─────────────────────────────────────────────────────────┘
```

---

## Что это означает для вашей команды (организационно)

|Day-2 артефакт|Кто производит|Зачем|
|---|---|---|
|**Матрица совместимости версий**|Ваша команда (интеграция)|Какой upgrade-путь разрешён|
|**Полный bundle + hotfix-bundle**|Ваш конвейер сборки|Полные релизы и точечные патчи|
|**Upgrade-тесты в CI**|Ваша команда|Тестировать не только установку, но и **обновление с предыдущих версий**|
|**Upgrade-хуки модулей**|Команды разработки (по контракту)|Миграции БД, совместимость|
|**Runbook’и Day-2**|Ваша команда + внедрение|Инструкции для операторов заказчика|

> **Ключевой сдвиг:** ваш CI-конвейер должен тестировать не только «чистую установку», но и **сценарии обновления N-1 → N и N-2 → N**. Это часто упускают, и это главный источник инцидентов на Day-2.



# 05. Отдельные аспекты


## 5.1 Концепция Undercloud, Overcloud


Терминология взята из модели TripleO/OpenStack, но применима к PaaS: **Undercloud** — управляющий слой (seed/bootstrap), который разворачивает и обслуживает **Overcloud** — целевую платформу для рабочих нагрузок заказчика.

### Концептуальная модель

```
┌──────────────────────────────────────────────────────────┐
│  OPERATOR (инженер внедрения)                              │
└───────────────────────────┬──────────────────────────────┘
                            │ запускает bundle
                            ▼
┌──────────────────────────────────────────────────────────┐
│  UNDERCLOUD (управляющий контур)                          │
│  • Bootstrap-node / seed                                  │
│  • Встроенный registry (offline артефакты)                │
│  • Platform-Installer + state store                       │
│  • Provisioning (IPAM, DHCP/PXE, inventory)               │
│  • Deployment-orchestrator (разворачивает Overcloud)      │
│  • CA / секреты / PKI bootstrap                           │
└───────────────────────────┬──────────────────────────────┘
                            │ разворачивает и управляет
                            ▼
┌──────────────────────────────────────────────────────────┐
│  OVERCLOUD (целевая PaaS-платформа)                       │
│  • Control plane (API, etcd/БД, scheduler)                │
│  • Data plane (worker-узлы)                               │
│  • Платформенные модули команд разработки                 │
│  • Заказчиские нагрузки                                   │
└──────────────────────────────────────────────────────────┘
```


#### Ключевые архитектурные решения

|Аспект|Решение|
|---|---|
|**Зачем Undercloud отдельно**|Изоляция управляющей логики; повторное использование для upgrade/scale; единый источник артефактов в offline|
|**State store**|Каждая фаза идемпотентна, фиксирует состояние → рестарт с любой точки|
|**Rollback**|Откат по точкам фиксации (`undercloud_ready`, `overcloud_control_ready`, и т.д.)|
|**Offline**|Все образы и charts — в bundle, registry поднимается на Undercloud|
|**Контракт модулей**|Waves и зависимости строятся из module-manifest команд разработки|
|**День 2**|Undercloud остаётся жить → upgrade, scale, patch управляются через него|

#### Сводная диаграмма потока

```
[Bundle] → Phase 0: Подготовка
              ↓
         Phase 1: Undercloud ──────┐ (registry, orchestrator, PKI, provisioning)
              ↓                     │
         Phase 2: Provisioning      │ управляется
              ↓                     │ Undercloud
         Phase 3: Control Plane     │
              ↓                     │
         Phase 4: Модули (waves)  ──┘
              ↓
         Phase 5: Валидация → Приёмка
```

### Описание фаз инсталляции
#### ФАЗА 0. Подготовка (Pre-bootstrap)

```
0.1  Распаковка bundle на bootstrap-узле
0.2  Проверка подписи и checksums всех артефактов
0.3  Загрузка inventory целевых узлов (или autodiscovery)
0.4  Валидация topology.yaml (роли узлов, сети, размеры)
```

**Артефакты на входе:**

```yaml
# topology.yaml
undercloud:
  node: bootstrap-01
  networks: {provisioning: 10.0.0.0/24, mgmt: 10.0.1.0/24}
overcloud:
  control_plane: [ctrl-01, ctrl-02, ctrl-03]
  workers: [wrk-01, wrk-02, wrk-03]
  storage: [stor-01, stor-02]
```

---

#### ФАЗА 1. Развёртывание Undercloud

```
1.1  PREFLIGHT (bootstrap-узел)
     ├─ ОС, ядро, ресурсы CPU/RAM/disk
     ├─ Сетевая связность до целевых узлов
     ├─ Доступность портов, отсутствие конфликтов
     └─ Права (root/sudo), SELinux/AppArmor

1.2  Поднятие встроенного REGISTRY
     └─ Загрузка всех OCI-образов из bundle (offline)

1.3  Установка PLATFORM-INSTALLER
     ├─ State store (БД состояния установки)
     └─ Orchestrator-сервис

1.4  Инициализация PROVISIONING-сервисов
     ├─ IPAM / DHCP / PXE (для bare-metal)
     ├─ Inventory-сервис
     └─ Image-сервис (golden-образы ОС для overcloud)

1.5  PKI / Secrets bootstrap
     ├─ Генерация корневого CA
     ├─ Создание секретов для overcloud-компонентов
     └─ Vault / secret-store инициализация

1.6  POSTFLIGHT Undercloud
     └─ Health-checks всех сервисов управляющего контура
```

**Точка фиксации:** `undercloud_ready` → сохранение state, возможность rollback.

---

#### ФАЗА 2. Provisioning узлов Overcloud

```
2.1  DISCOVERY / INTROSPECTION узлов
     ├─ Сбор hardware-профилей (CPU, RAM, диски, NIC)
     └─ Сопоставление с ролями из topology.yaml

2.2  Подготовка узлов
     ├─ bare-metal: PXE-boot → разметка → установка ОС из golden-image
     ├─ VM: создание ВМ через provider (vSphere/OpenStack/cloud)
     └─ existing-hosts: проверка готовности уже поднятых узлов

2.3  Базовая настройка узлов
     ├─ Сеть (bonding, VLAN, MTU)
     ├─ Container runtime
     ├─ Раскатка CA-сертификатов с Undercloud
     └─ Регистрация узлов в Undercloud-inventory
```

**Точка фиксации:** `nodes_provisioned`.

---

#### ФАЗА 3. Развёртывание Overcloud — Control Plane

```
3.1  Установка кластерного слоя
     ├─ etcd / распределённая БД (кворум на control-узлах)
     ├─ API-сервер платформы
     └─ Scheduler / controller-manager

3.2  Подключение к Undercloud-registry
     └─ Образы тянутся из встроенного registry (offline)

3.3  Системные компоненты
     ├─ CNI (сеть)
     ├─ CSI (storage)
     ├─ Ingress / API-gateway
     └─ DNS

3.4  HA / кворум-проверки
     └─ Подтверждение работоспособности control plane
```

**Точка фиксации:** `overcloud_control_ready`.

---

#### ФАЗА 4. Развёртывание Overcloud — Платформенные модули

Здесь работает ваш **контракт с командами разработки** (module-manifest).

```
4.1  RESOLVE графа зависимостей модулей
     └─ Построение порядка установки из requires/provides

4.2  Поэтапная установка модулей (waves)
     wave-1: infra-модули (postgres, очереди, кэш)
     wave-2: core-сервисы (identity, api-gateway)
     wave-3: платформенные сервисы (CI/CD, registry PaaS)
     wave-4: UI / порталы

     На каждый модуль:
     ├─ Preflight модуля (из манифеста)
     ├─ Применение charts/манифестов
     ├─ Healthcheck (endpoint из манифеста)
     └─ Фиксация в state store

4.3  Конфигурация интеграций между модулями
     └─ Service discovery, секреты, маршруты
```

**Точка фиксации:** `platform_modules_ready`.

---

#### ФАЗА 5. Валидация и приёмка

```
5.1  POSTFLIGHT Overcloud
     ├─ End-to-end smoke-тесты платформы
     ├─ Проверка всех API-эндпоинтов
     └─ Тест развёртывания тестовой нагрузки

5.2  Acceptance-отчёт
     ├─ Версии всех модулей и компонентов
     ├─ Результаты проверок
     └─ Карта установленной топологии

5.3  Передача артефактов
     ├─ kubeconfig / доступы
     ├─ Сохранение полного state (для upgrade/rollback)
     └─ Документ приёмки → коммерческим/операционным подразделениям
```



## 5.2 Структура инсталлятора.  Infra, Platform


### Ключевой принцип разделения

```
┌─────────────────────────────────────────────────────────────┐
│  Infra-Installer (устанавливает СРЕДУ для установки)         │
│  • Ответственность: "подготовить сцену"                      │
│  • Результат: рабочий Undercloud с Platform-Installer внутри │
│  • Выполняется 1 раз (Day-1)                                 │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  Platform-Installer (устанавливает ПЛАТФОРМУ)                │
│  • Ответственность: "накатить сервисы на подготовленную сцену"│
│  • Результат: работающий Overcloud с модулями                │
│  • Выполняется многократно (Day-1 + Day-2)                   │
└─────────────────────────────────────────────────────────────┘
```

---

### Границы ответственности

| Аспект                      | Infra-Installer                           | Platform-Installer                               |
| --------------------------- | ----------------------------------------- | ------------------------------------------------ |
| **Цель**                    | Установить Undercloud                     | Установить/обновлять Overcloud                   |
| **Выход**                   | Подготовленный bootstrap-узел с сервисами | Рабочая PaaS-платформа                           |
| **Частота запуска**         | Один раз (при первоначальной установке)   | Многократно (install, upgrade, scale, patch)     |
| **Знает о модулях?**        | НЕТ                                       | ДА (читает module-manifest)                      |
| **Управляет provisioning?** | НЕТ (только проверяет bootstrap-узел)     | НЕТ (через provisioning-сервисы, но не напрямую) |
| **Управляет state store?**  | ДА (создаёт структуру, пишет checkpoint)  | ДА (читает/пишет состояние модулей)              |
| **Живёт внутри**            | Запускается из bundle на bootstrap-узле   | Как сервис внутри Undercloud                     |

---

### Подробное разделение по фазам

#### Фаза 0-1: Infra-Installer (установка Undercloud)

```
Infra-Installer выполняет:
├── 0.1 Распаковка bundle, проверка подписей
├── 0.2 Preflight bootstrap-узла (ОС, ресурсы, права)
├── 0.3 Валидация topology.yaml (только undercloud-часть)
├── 1.1 Установка registry (pull-through mode)
├── 1.2 Установка State Store (инициализация БД/etcd)
├── 1.3 Установка Provisioning-сервисов (DHCP, PXE, IPAM, inventory)
├── 1.4 Установка самого Platform-Installer (как сервис/под)
├── 1.5 PKI/CA bootstrap, генерация секретов
├── 1.6 Health-check Undercloud
└── 1.7 Checkpoint: undercloud_ready
```

**Что НЕ делает Infra-Installer:**
- ❌ Не провижнит узлы overcloud
- ❌ Не знает про модули платформы
- ❌ Не устанавливает control plane
- ❌ Не управляет Day-2 операциями (это уже Platform-Installer)

---

#### Фаза 2-5: Platform-Installer (установка Overcloud)

```
Platform-Installer (запускается из Undercloud) выполняет:
├── 2.1 Discovery / Provisioning узлов overcloud (через provisioning-сервисы)
├── 2.2 Установка базовой ОС, containerd, сети на узлах
├── 2.3 Checkpoint: nodes_provisioned
├── 3.1 Установка control plane (etcd, API, scheduler)
├── 3.2 Установка CNI, CSI, Ingress, DNS
├── 3.3 Checkpoint: overcloud_control_ready
├── 4.1 Resolve графа зависимостей модулей
├── 4.2 Установка модулей по waves
├── 4.3 Checkpoint: platform_modules_ready
└── 5.x Валидация, smoke-тесты, приёмка
```

**Что Platform-Installer НЕ делает:**
- ❌ Не переустанавливает Undercloud
- ❌ Не управляет registry (только использует его)
- ❌ Не инициализирует State Store (только читает/пишет)

---

### Архитектурная схема (обновлённая)

```mermaid
flowchart TB
    subgraph Bootstrap["Bootstrap Node (начало установки)"]
        A1["Infra-Installer<br>(запускается из CLI)"]
    end

    subgraph Undercloud["Undercloud (после работы Infra-Installer)"]
        direction TB
        B1["Platform-Installer<br>(сервис/под)"]
        B2["State Store"]
        B3["Registry"]
        B4["Provisioning-сервисы"]
    end

    subgraph Overcloud["Overcloud (устанавливается Platform-Installer)"]
        C1["Control Plane"]
        C2["Platform Modules"]
    end

    A1 -->|"Устанавливает"| B1
    A1 -->|"Инициализирует"| B2
    A1 -->|"Разворачивает"| B3
    A1 -->|"Настраивает"| B4
    
    B1 -->|"Управляет через"| B4
    B1 -->|"Читает/пишет"| B2
    B1 -->|"Использует образы из"| B3
    B1 -->|"Устанавливает"| C1
    B1 -->|"Устанавливает"| C2
```

---

### Контракт между Infra-Installer и Platform-Installer

Это ключевой момент: Platform-Installer **не знает**, как его установили. Он получает готовое окружение.

```yaml
# interface.yaml — что Platform-Installer ожидает от Infra-Installer

expected_environment:
  state_store:
    endpoint: "http://localhost:8080"   # или файловый путь
    schema_version: 1
  registry:
    endpoint: "http://localhost:5000"
    pull_through_mode: true
  provisioning_services:
    inventory_api: "http://localhost:8081"
    ipam_api: "http://localhost:8082"
    bmc_driver: "ipmi|redfish"
```

Platform-Installer **не должен знать**:
- Как поднят registry (docker podman? какой порт?)
- Где физически хранится state (etcd? postgres? файл?)
- Какие именно provisioning-сервисы используются

> Это позволяет **заменять реализации** Infra-Installer (например, для разных сред: bare-metal, VM, cloud).

---

### Что меняется в Day-2 сценариях

| Сценарий | Кто отвечает | Почему |
|----------|--------------|--------|
| **Upgrade платформы** | Platform-Installer | Работает с модулями, зависимостями, waves |
| **Upgrade Undercloud** | Infra-Installer | Обновление registry, state store, provisioning-сервисов |
| **Scale (добавление узлов)** | Platform-Installer | Через provisioning-сервисы |
| **Patch модуля** | Platform-Installer | Hotfix-bundle → Platform-Installer |
| **Backup/Restore** | Platform-Installer + Infra-Installer | Каждый отвечает за свои данные |
| **Rollback** | Platform-Installer | Только Overcloud-часть |

#### Важное замечание про Upgrade Undercloud

```
Upgrade Undercloud (редко, но бывает):
  1. Platform-Installer создаёт полный backup состояния модулей
  2. Infra-Installer обновляет себя (новый registry, новый state store)
  3. Platform-Installer восстанавливается на новом Undercloud
```

---

### Что это даёт организационно

```
┌─────────────────────────────────────────────────────────────┐
│  Команда A: Infra-Installer                                  │
│  • Отвечает за установку Undercloud                          │
│  • Знает про PXE/DHCP/IPMI, registry, state store           │
│  • Интерфейс: "подготовить среду для Platform-Installer"    │
│  • Технологии: Go/Ansible, работа с железом                 │
└─────────────────────────────────────────────────────────────┘
                              ↓
                    (чёткий API-контракт)
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  Команда B: Platform-Installer                               │
│  • Отвечает за установку Overcloud и модулей                │
│  • Знает про module-manifest, зависимости, waves, Helm      │
│  • Интерфейс: "установить платформу на подготовленную среду"│
│  • Технологии: Kubernetes, Helm, CRD, operators             │
└─────────────────────────────────────────────────────────────┘
```

---

### Рекомендация по реализации

**Вариант 1 (легковесный):** Platform-Installer — это просто **режим работы** того же бинаря

```bash
# Infra-Installer mode
$ installer infra --bundle ./paas-bundle.tar.gz --topology topology.yaml

# Platform-Installer mode (после того как Undercloud поднят)
$ installer platform --state undercloud_ready --target overcloud
```

**Вариант 2 (строгое разделение):** два независимых бинаря

```bash
# Шаг 1
$ infra-installer --bundle ./bundle.tar.gz --bootstrap-node bootstrap-01

# Шаг 2 (на Undercloud, после того как infra-installer завершился)
$ platform-installer --state-store localhost:8080 --registry localhost:5000
```



## 5.3 Контракт c командами разработки

Это критично для вашей роли интеграционного хаба. Каждый модуль поставляет:

yaml

```yaml
# module-manifest.yaml
module: identity-service
version: 2.3.1
requires:
  - postgres >= 14
  - module: api-gateway >= 1.5
provides: [auth-api]
artifacts:
  images: [...]
  charts: [...]
preflight:
  - check: cpu_cores >= 2
healthcheck:
  endpoint: /healthz
config_schema: ./schema.json
```

**Зафиксированный манифест-контракт** позволит автоматически:

- валидировать модули на входе в ваш конвейер,
- строить граф зависимостей,
- отклонять несовместимые версии до сборки.



## 5.4 Сохранение точки фиксации - State

#### Что такое State

**State (состояние)** — это структурированная запись о том, **что уже установлено, в какой версии, на каких узлах и с каким результатом**. Это «память» инсталлятора между запусками.

### Что такое точка фиксации (checkpoint)

**Точка фиксации** — момент, когда крупный этап завершён успешно и его результат записан в state. После этого этап считается «пройденным» и при повторном запуске **не выполняется заново**.

#### Структура State (пример)

yaml

```yaml
# state.yaml — хранится в State Store на Undercloud
installation_id: paas-cust-A-2024
bundle_version: 3.2.1
current_phase: platform_modules
checkpoints:
  undercloud_ready:
    status: completed
    timestamp: 2024-06-01T10:15:00Z
    artifacts: {registry: up, pki: initialized}
  nodes_provisioned:
    status: completed
    nodes: [ctrl-01, ctrl-02, ctrl-03, wrk-01]
  overcloud_control_ready:
    status: completed
    components: {etcd: 3/3, api: healthy}
  platform_modules:
    status: in_progress
    modules:
      identity-service: {version: 2.3.1, status: deployed}
      api-gateway:      {version: 1.5.0, status: deploying}
      billing:          {status: pending}
```

#### Где физически хранится State

|Вариант|Когда применять|
|---|---|
|**БД на Undercloud** (Postgres/etcd)|Постоянный Undercloud, Day-2 management|
|**ConfigMap/CRD в K8s**|Если Undercloud сам на Kubernetes|
|**Файл + объектное хранилище**|Простые сценарии, бэкап в S3-совместимое|

> Важно: state должен быть **в надёжном хранилище с бэкапом** — его потеря = потеря управляемости установкой.

#### Как происходит фиксация (механика)

```
Для каждого шага PLATFORM-INSTALLER делает:

1. CHECK    — а не сделано ли уже? (читает state)
              если status=completed → ПРОПУСК шага
              
2. APPLY    — выполняет действие (helm install, провижн узла…)

3. VERIFY   — проверяет результат (healthcheck, кворум…)
              если FAIL → retry / rollback
              
4. COMMIT   — записывает в state:
              status=completed, версия, timestamp, артефакты
              ← это и есть «сохранение точки фиксации»
```

```mermaid
sequenceDiagram
    participant Operator
    participant Platform-Installer
    participant StateStore

    Operator->>Platform-Installer: Запуск установки или обновления
    Platform-Installer->>StateStore: Читает checkpoint для этапа (напр. overcloud_control_ready)
    alt Вы уже на этом этапе?
        Platform-Installer-->>Operator: Пропускает шаг
    else Нет checkpointа
        Platform-Installer->>Platform-Installer: Исполнение шага (например, запускает helm)
        Platform-Installer->>Platform-Installer: Проверка/healthcheck
        Platform-Installer->>StateStore: Записывает checkpoint и состояние
        Platform-Installer-->>Operator: Этап завершён успешно
    end
```

#### Зачем это нужно — три ключевых свойства

**1. Идемпотентность / Resume (возобновление)**

```
Установка упала на Фазе 4 (модуль billing)
        ↓
Повторный запуск Platform-Installer
        ↓
Platform-Installer читает state:
  ✓ undercloud_ready    → пропустить
  ✓ nodes_provisioned   → пропустить
  ✓ control_ready       → пропустить
  ► platform_modules    → продолжить с billing
```

Не нужно начинать с нуля — экономия часов на больших инсталляциях.

**2. Rollback (откат)**

```
Сбой при установке модуля
        ↓
Platform-Installer откатывается к последней успешной точке (overcloud_control_ready)
        ↓
Удаляет частично применённый модуль, восстанавливает state
```

**3. Upgrade / Day-2**

```
Через 3 месяца приходит bundle 3.3.0
        ↓
Platform-Installer сравнивает: state(3.2.1) vs желаемое(3.3.0)
        ↓
Вычисляет только разницу → обновляет только изменённые модули
```

---

### Связь трёх терминов воедино

```
                  PLATFORM-INSTALLER
                  (управляет всем)
                  /       |        \
                 /        |         \
         читает/пишет   командует   командует
              ↓            ↓            ↓
          ┌────────┐  ┌──────────────┐  ┌──────────┐
          │ STATE  │  │ PROVISIONING │  │  Helm /  │
          │ STORE  │  │   сервисы    │  │ kubectl  │
          └────────┘  └──────────────┘  └──────────┘
          память      готовит узлы     ставит софт
```

- **PLATFORM-INSTALLER** — дирижёр, принимает решения и выполняет шаги
- **PROVISIONING-сервисы** — один из исполнителей (готовит инфраструктуру)
- **State** — память дирижёра о проделанной работе



## 5.5 PROVISIONING-сервисы (сервисы подготовки инфраструктуры)


**Что это:** набор сервисов на Undercloud, которые **создают и подготавливают узлы** (физические или виртуальные) до того, как на них поедет платформа.

Это слой между «голым железом/гипервизором» и «готовой к установке ОС».

**Состав:**

|Сервис|Назначение|Пример технологии|
|---|---|---|
|**IPAM**|Управление выдачей IP-адресов узлам|NetBox, встроенный|
|**DHCP**|Раздача сетевых настроек при загрузке|dnsmasq, ISC DHCP|
|**PXE / TFTP**|Сетевая загрузка bare-metal узлов по сети|iPXE|
|**Image service**|Хранение и раздача golden-образов ОС|osie, локальный HTTP|
|**Inventory**|Реестр всех узлов, их ролей и состояния|БД на Undercloud|
|**BMC-драйвер**|Управление питанием железа (вкл/выкл, boot)|IPMI, Redfish|

**Как это работает для bare-metal:**

```
1. Узел включается (питание через IPMI/Redfish ← Undercloud)
       ↓
2. Сетевая карта делает PXE-boot → запрос в DHCP
       ↓
3. DHCP отвечает: вот IP + адрес загрузчика (TFTP)
       ↓
4. Узел грузит загрузчик → тянет golden-образ ОС (Image service)
       ↓
5. Установка ОС → разметка дисков → базовая настройка
       ↓
6. Узел регистрируется в Inventory как «готовый»
```

**Для VM:** PXE/DHCP не нужны — вместо них **provider-плагин** (vSphere API, OpenStack Nova, cloud API) создаёт ВМ из шаблона.

> Provisioning отвечает на вопрос: **«откуда взялись готовые к работе узлы с ОС и сетью»**. Реальные аналоги: OpenStack Ironic, Metal³, MAAS, Tinkerbell.
