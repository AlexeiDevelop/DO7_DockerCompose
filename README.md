
## Part 1. Запуск нескольких Docker-контейнеров с использованием Docker Compose

1) Напиши Dockerfile для каждого отдельного микросервиса. Необходимые зависимости описаны в материалах. В отчете отобрази размер собранных образов любого сервиса различными способами.

- Основное - 9 сервисов
- Из них 7 сервисов - это Java приложения - Собираются сборщиком Maven
- Сборщик описан файлом pom.xml
- Это основной конфигурационный файл в проекте (сервисе), который описывает его структуру, зависимости и настройки
- Нас интересует сборка готового java-сервиса - значит нужно собрать в .jar файл, запустить его
- Так у сборщика есть несколько основных команд:
- `mvn clean` - Удаляет папку target/ со всеми предыдущими сборками
- `mvn compile` - Компилирует java файлы в байт код - но не создает jar
- `mvn package` - Компилирует, запускает тесты, создает jar - 
- `mvn test` - понятно запускает тесты 
- `mvn dependency:go-offline` - Скачивает ВСЕ зависимости проекта в локальный кэш (~/.m2/repository)
- Тем самым, если зависимости не менялись, а src менялся - сборка потребует куда меньше времени чем в 1ый раз
- Так как зависимости не будут скачиваться заново каждый раз
- Работает безопасно, так как зависит от изменений в pom.xml файле - который мы будем копировать самым первым
- Тем самым при его изменении - скачаются и нужные зависимости если их не было/изменений нет - зависимости не качаются, сборка ускоряется

- Также нас интересует mvnw - это Maven Wrapper script (обертка Maven) - исполняемый скрипт (для Unix-систем) или bat-файл (для Windows),
который позволяет запускать Maven без необходимости его предварительной установки. Он скачивает указанную версию Maven
и запускает её.

- .mvn - директория конфигурации wrapper

- Тогда нам необходимо скачать оба этих файла, запускать команды Maven - применяя готовую обертку

- Wrapper будет использовать готовую версию из файла - а если она не подойдет - скачает иную
- Суть в том, что мы не знаем насколько для разработки критична версия Maven 
- Тогда для корректной сборки зависимостей можно применить слой:

`FROM maven:3.8.6-openjdk-8 AS build`

А затем - легкий и последний слой для 

`FROM eclipse-temurin:8-jre-alpine`

- В целом нам понадобятся следующие образы для предварительной сборки:

- `docker pull rabbitmq:3-management-alpine` (для очередей сообщений RabbitMQ, т.е. для асинхронной передачи данных между сервисами)
- `docker pull postgres:14-alpine3.22` (для PostgreSQL, в которой будут храниться данные всех наших сервисов) - версия для ARM64 - т.к. Mac на M1 
- `docker pull maven:3.8.6-openjdk-8` (для сборки Java-сервиса и JDK) 
- `docker pull arm64v8/eclipse-temurin:8-jre-jammy` (для запуска JAR-файлов) - версия для ARM64 - т.к. Mac на M1

- Так начнем с такого Dockerfile для session-service:

![text](images/1.png)

- Однако уже здесь вижно, что появляется ошибка именного с Maven-Wrapper 
- Тогда используем конфигурацию с Wrapper встроенным в image

- После одной из неудачных сборок - забыл исправить строчку - можно как раз увидеть работу кэширования в действии - сборка собралась всего за 9 секунд - по причине того, что ранее зависимости уже были установлены

- Вот итоговый Dockerfile и его успешная сборка

![text](images/2.png)

- Теперь запускаем контейнер - по идее он не должен запуститься без БД, что и видим

![text](images/3.png)

- Это отчетливо видно в логах

![text](images/4.png)

- Dockerfile для bd

![text](images/5.png)

- Сборка проходит успешно

![text](images/6.png)

- Пропишем остальные Dockerfile и попробуем прописать общий yml

- Dockerfile для hotel-service
![text](images/7.png)

- Dockerfile для payment-service
![text](images/8.png)

- Dockerfile для loyalty-service
![text](images/9.png)

- Dockerfile для report-service
![text](images/10.png)

- Dockerfile для booking-service
![text](images/11.png)

- Dockerfile для gateway-service
![text](images/12.png)

- Теперь проверим как собираются образы, заодно будет виден их окончательный размер
- У нас уже собраны database и session-service

- Собран hotel-service
![text](images/13.png)

- Собран payment-service
![text](images/14.png)

- Собран loyalty-service
![text](images/15.png)

- Собран report-service
![text](images/16.png)

- Собран bookinsg-service
![text](images/17.png)

- Собран gateway-service
![text](images/18.png)


2) Напишем Docker Compose файл, который осуществляет корректное взаимодействие сервисов. Проброс портов для доступа к gateway service и session service из локальной машины.

- Описываем docker-compose.yml

```yml
version: "3.3"

services:
  postgres:
    build: ./services/database
    container_name: postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - app-network
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  rabbitmq:
    image: rabbitmq:3-management-alpine
    container_name: rabbitmq
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    networks:
      - app-network
    ports:
      - "5672:5672"
      - "15672:15672"
    healthcheck:
      test: ["CMD", "rabbitmqctl", "status"]
      interval: 10s
      timeout: 5s
      retries: 5

  session-service:
    build: ./services/session-service
    container_name: session-service
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: users_db
      SERVER_PORT: 8081
    networks:
      - app-network
    ports:
      - "8081:8081"

  hotel-service:
    build: ./services/hotel-service
    container_name: hotel-service
    depends_on:
      - postgres
      - session-service
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: hotels_db
      SERVER_PORT: 8082
    networks:
      - app-network

  payment-service:
    build: ./services/payment-service
    container_name: payment-service
    depends_on:
      - postgres
      - session-service
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: payments_db
      SERVER_PORT: 8084
    networks:
      - app-network

  loyalty-service:
    build: ./services/loyalty-service
    container_name: loyalty-service
    depends_on:
      - postgres
      - session-service
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: balances_db
      SERVER_PORT: 8085
    networks:
      - app-network

  report-service:
    build: ./services/report-service
    container_name: report-service
    depends_on:
      rabbitmq:
        condition: service_healthy
      postgres:
        condition: service_healthy
      session-service:
        condition: service_started
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: statistics_db
      RABBIT_MQ_HOST: rabbitmq
      RABBIT_MQ_PORT: 5672
      RABBIT_MQ_USER: guest
      RABBIT_MQ_PASSWORD: guest
      RABBIT_MQ_QUEUE_NAME: messagequeue
      RABBIT_MQ_EXCHANGE: messagequeue-exchange
      SERVER_PORT: 8086
    networks:
      - app-network

  booking-service:
    build: ./services/booking-service
    container_name: booking-service
    depends_on:
      rabbitmq:
        condition: service_healthy
      postgres:
        condition: service_healthy
      session-service:
        condition: service_started
      hotel-service:
        condition: service_started
      payment-service:
        condition: service_started
      loyalty-service:
        condition: service_started
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: reservations_db
      RABBIT_MQ_HOST: rabbitmq
      RABBIT_MQ_PORT: 5672
      RABBIT_MQ_USER: guest
      RABBIT_MQ_PASSWORD: guest
      RABBIT_MQ_QUEUE_NAME: messagequeue
      RABBIT_MQ_EXCHANGE: messagequeue-exchange
      HOTEL_SERVICE_HOST: hotel-service
      HOTEL_SERVICE_PORT: 8082
      PAYMENT_SERVICE_HOST: payment-service
      PAYMENT_SERVICE_PORT: 8084
      LOYALTY_SERVICE_HOST: loyalty-service
      LOYALTY_SERVICE_PORT: 8085
      SERVER_PORT: 8083
    networks:
      - app-network

  gateway-service:
    build: ./services/gateway-service
    container_name: gateway-service
    depends_on:
      session-service:
        condition: service_started
      hotel-service:
        condition: service_started
      booking-service:
        condition: service_started
      payment-service:
        condition: service_started
      loyalty-service:
        condition: service_started
      report-service:
        condition: service_started
    environment:
      SESSION_SERVICE_HOST: session-service
      SESSION_SERVICE_PORT: 8081
      HOTEL_SERVICE_HOST: hotel-service
      HOTEL_SERVICE_PORT: 8082
      BOOKING_SERVICE_HOST: booking-service
      BOOKING_SERVICE_PORT: 8083
      PAYMENT_SERVICE_HOST: payment-service
      PAYMENT_SERVICE_PORT: 8084
      LOYALTY_SERVICE_HOST: loyalty-service
      LOYALTY_SERVICE_PORT: 8085
      REPORT_SERVICE_HOST: report-service
      REPORT_SERVICE_PORT: 8086
      SERVER_PORT: 8087
    networks:
      - app-network
    ports:
      - "8087:8087"

networks:
  app-network:
    driver: bridge

volumes:
  postgres_data:
```

3) Собери и разверни веб-сервис с помощью написанного Docker Compose файла на локальной машине.

- Запускаем

- Сборка прошла успешно
![text](images/19.png)

- Так как запускали без флага `-d` видна работа сервисов 
![text](images/20.png)

- Также проверим работу сервисов через `docker ps` 
![text](images/21.png)

4) Прогони заготовленные тесты через postman и удостоверься, что все они проходят успешно. Инструкцию по запуску тестов можно найти в материалах. В отчете отобрази результаты тестирования.

- Postman требует GUI для корректной работы
- Поэтому с помощью ВПН - я скачал его на хост машину

- Дальше проверим можем ли мы с хоста достучаться до сервиса gateway при этом сам сервис получает ли информацию от hotels

- Можем - значит в Postman мы не будем менять localhost в environments так как он просто возьмет этот IP для запроса на нужном порту - как и стоит по умолчанию
![text](images/22.png)

- Дальше нужен файл для импорта с ВМ - импортируем его
![text](images/23.png)

- Запускаем тесты - видим корректную работу
![text](images/24.png)

## Part 2. Создание виртуальных машин


1) Установи и инициализируй Vagrant в корне проекта. Напиши Vagrantfile для одной виртуальной машины. Перенеси исходный код веб-сервиса в рабочую директорию виртуальной машины. Помощь по vagrant ты найдешь в материалах.

- Часть1 была реализована на ВМ, при этом как выяснилось в процессе далее мы работаем с Vagrant - позволяющим поднимать ВМ
- Сейчас не стоит цель изучения вложенной виртуализации поэтому установим Vagrant на хост

- Качаем Vagrant
![text](images/25.png)

- Создадим папку для работы с Vagrant, где его далее и инициализируем
![text](images/26.png)

- В доке по Vagrant предлагается команда `VBoxManage setextradata global "VBoxInternal/Devices/pcbios/0/Config/DebugLevel"` 
- Она включает вывод отладочной информации BIOS (загрузчика) в лог виртуальной машины. 
- Это может помочь при диагностике проблем с загрузкой, особенно если гостевая ОС не стартует.
- Тем не менее мы еще не тестировали запуск ВМ, такчто не будет применять настройку до момента наличия проблем

- Далее есть два пути - инициализировать Vagrant с прямым указанием образа
- Либо инициализировать и заполнить конфиг файл Vagrant (выбираем этот путь)

![text](images/27.png)

- Также скопируем src - исходынй код на Хост машину находясь в папке Vagrant-а
- Для экономии места, наверно стоило копировать только services + docker-compose.yml - тогда просто удалим ненужное

`scp -r patrickm@localhost:~/projects/DO7_Docker_Compose.ID_1219717-1/src .`

![text](images/28.png)

- Пробуем следующий файл конфигурации - его разбор в комментариях
![text](images/29.png)

- Запускаем и видим ошибку, все таки нужен box с другой версией. Меняем строчку на Vagranfile на `machine.vm.box = "ubuntu/jammy64"` - box собирается
![text](images/30.png)

- Видим ошибку - `hostname` не должен содержать тире и подобные знаки
![text](images/31.png)

- Меняем строчку пробуем поднять повторно
![text](images/32.png)

- Снова ошибка - похоже на проблемы с архитектурой - будем пробовать другого провайдера - UTM
![text](images/33.png)

- `brew install --cask utm`
- Также нам нужен плагин для vagrant `vagrant plugin install vagrant-utm`
- Но он также не будет доступен для РФ пользователей - либо ВПН, либо пробуем напрямую с GitHub:
`vagrant plugin install vagrant-utm --plugin-clean-source --plugin-source https://rubygems.org`
- Прямой доступ тоже блокируется

- Попробуем скачать напрямую tar. архив плагина и собрать его в исполняемый файл - передать в качесвте плагина
- `https://github.com/naveenrajm7/vagrant_utm/releases` - качаем архив, распаковываем его
- Собираем плагин `gem build vagrant_utm.gemspec`
- Устанавливаем его `vagrant plugin install /Users/aleksejcekunov/Desktop/all_IT/vagrant_utm-0.1.5/vagrant_utm-0.1.5.gem` - 

- Плагин установился и должен успешно работать
![text](images/34.png)

- После долгого изучения работы Vagrant удалось установить следующий box через провайдер UTM
![text](images/35.png)

- Проверим статус машины
![text](images/36.png)

2) Зайди через консоль внутрь виртуальной машины и удостоверься, что исходный код встал, куда нужно. Останови и уничтожь виртуальную машину.

- Зайдем на нее
![text](images/37.png)

- Проверим наличие папки с исходниками сервисов
![text](images/38.png)

- Выходим
- Останавливаем машину
- Уничтожаем
- Проверяем статус
![text](images/39.png)


## Part 3. Создание простейшего Docker Swarm

1) Модифицируй Vagrantfile для создания трех машин: manager01, worker01, worker02. Напиши shell-скрипты для установки Docker внутрь машин, инициализации и подключения к Docker Swarm. Помощь с Docker Swarm ты найдешь в материалах.

- Подготовим скрипт для загрузки docker на ВМки
![text](images/40.png)

- Диапазон сети, создаваемой UTM 192.168.56.**
- Выдадим адреса со следующей логикой manager - 192.168.56.01, worker1 - 192.168.56.10, worker2 - 192.168.56.20

- Оформим скрипт для добавления токена воркерам
![text](images/41.png)

- Теперь скрипт подключения worker-ов к manager.
![text](images/42.png)

- Немного о портах менеджера:
- Порт 2377 — это стандартный порт для управления Docker Swarm (control plane). Он используется для:

- Приёма новых нод в кластер — когда воркер выполняет docker swarm join, он обращается к менеджеру именно на этот порт.

- Обмена управляющей информацией между менеджером и всеми нодами (например, рассылка заданий, обновление состояния сервисов).

- Теперь необходимо модифицировать Vagrantfile
![text](images/43.png)

2) Загрузи собранные образы на Docker Hub и модифицируй Docker Compose файл для подгрузки расположенных на Docker Hub образов.

- Регистрируемся на DockerHub - я использовал аккаунт Google

- Так как мы собирали образы изначально на ВМ, нужно их собрать теперь на хост машине

- Проверим что контейнеры успешно поднимаются и работают на хосте - затем остановим их
![text](images/44.png)

- Логинимся на DockerHub
![text](images/45.png)

- Перетегируем образы, кроме RabbitMQ - итак использует из хаба. То же можно было сделать и с db - postgres
![text](images/46.png)

![text](images/47.png)

- Видим несоответсвие ника тегам - лучше создадим собственный аккаунт и зайдем под ним, также переименуем теги
- docker logout
- docker login
- Так как ник patrickm уже занят, будем использовать realpatrickm
![text](images/48.png)

- Теперь теги сработали корректно и мы смогли запушить первый образ - запушим так и остальные, проверим на dockerhub
![text](images/49.png)

- Видим загруженные образы на dockerhub
![text](images/50.png)

- Хорошо, теперь перепишем Docker-Compose - с той логикой, что мы будем использовать уже готовые образы с DockerHub

```yml
version: "3.3"

services:
  postgres:
    image: realpatrickm/postgres:1.0
    container_name: postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - app-network
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  rabbitmq:
    image: rabbitmq:3-management-alpine
    container_name: rabbitmq
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    networks:
      - app-network
    ports:
      - "5672:5672"
      - "15672:15672"
    healthcheck:
      test: ["CMD", "rabbitmqctl", "status"]
      interval: 10s
      timeout: 5s
      retries: 5

  session-service:
    image: realpatrickm/session-service:1.0
    container_name: session-service
    depends_on:
      - postgres
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: users_db
      SERVER_PORT: 8081
    networks:
      - app-network
    ports:
      - "8081:8081"

  hotel-service:
    image: realpatrickm/hotel-service:1.0
    container_name: hotel-service
    depends_on:
      - postgres
      - session-service
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: hotels_db
      SERVER_PORT: 8082
    networks:
      - app-network

  payment-service:
    image: realpatrickm/payment-service:1.0
    container_name: payment-service
    depends_on:
      - postgres
      - session-service
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: payments_db
      SERVER_PORT: 8084
    networks:
      - app-network

  loyalty-service:
    image: realpatrickm/loyalty-service:1.0
    container_name: loyalty-service
    depends_on:
      - postgres
      - session-service
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: balances_db
      SERVER_PORT: 8085
    networks:
      - app-network

  report-service:
    image: realpatrickm/report-service:1.0
    container_name: report-service
    depends_on:
      - rabbitmq
      - postgres
      - session-service
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: statistics_db
      RABBIT_MQ_HOST: rabbitmq
      RABBIT_MQ_PORT: 5672
      RABBIT_MQ_USER: guest
      RABBIT_MQ_PASSWORD: guest
      RABBIT_MQ_QUEUE_NAME: messagequeue
      RABBIT_MQ_EXCHANGE: messagequeue-exchange
      SERVER_PORT: 8086
    networks:
      - app-network

  booking-service:
    image: realpatrickm/booking-service:1.0
    container_name: booking-service
    depends_on:
      - rabbitmq
      - postgres
      - session-service
      - hotel-service
      - payment-service
      - loyalty-service
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: reservations_db
      RABBIT_MQ_HOST: rabbitmq
      RABBIT_MQ_PORT: 5672
      RABBIT_MQ_USER: guest
      RABBIT_MQ_PASSWORD: guest
      RABBIT_MQ_QUEUE_NAME: messagequeue
      RABBIT_MQ_EXCHANGE: messagequeue-exchange
      HOTEL_SERVICE_HOST: hotel-service
      HOTEL_SERVICE_PORT: 8082
      PAYMENT_SERVICE_HOST: payment-service
      PAYMENT_SERVICE_PORT: 8084
      LOYALTY_SERVICE_HOST: loyalty-service
      LOYALTY_SERVICE_PORT: 8085
      SERVER_PORT: 8083
    networks:
      - app-network

  gateway-service:
    image: realpatrickm/gateway-service:1.0
    container_name: gateway-service
    depends_on:
      - session-service
      - hotel-service
      - booking-service
      - payment-service
      - loyalty-service
      - report-service
    environment:
      SESSION_SERVICE_HOST: session-service
      SESSION_SERVICE_PORT: 8081
      HOTEL_SERVICE_HOST: hotel-service
      HOTEL_SERVICE_PORT: 8082
      BOOKING_SERVICE_HOST: booking-service
      BOOKING_SERVICE_PORT: 8083
      PAYMENT_SERVICE_HOST: payment-service
      PAYMENT_SERVICE_PORT: 8084
      LOYALTY_SERVICE_HOST: loyalty-service
      LOYALTY_SERVICE_PORT: 8085
      REPORT_SERVICE_HOST: report-service
      REPORT_SERVICE_PORT: 8086
      SERVER_PORT: 8087
    networks:
      - app-network
    ports:
      - "8087:8087"

networks:
  app-network:
    driver: overlay
    attachable: true

volumes:
  postgres_data:
```

3) Подними виртуальные машины и перенеси на менеджер Docker Compose файл. Запусти стек сервисов, используя написанный Docker Compose файл.

- При попытке поднять ВМки `vagrant up` видим ошибку.
![text](images/51.png)

- Либо мы неправильно указали путь монтирования папки, поэтому у worker-ов не получается получить IP, либо проблема в другом.
- Все дело в UTM, который использует иные диапазоны при создании сети, а именно 192.168.64.0/24
- В этом можем точно убедиться, просмотрев сетевые интерфейсы manager-а, который смог подняться
![text](images/52.png)

- Кроме того мы видим что manager получил адрес 192.168.64.2/24, потому что сеть задалась динамически, а мы пытались установить адрес статически
- Проблема не лечится синтаксисом Vagranfile, также судя по информации в интеренете
- Проблема либо в боксе, либо в том, что UTM не является классическим провайдером для Vagrant
- Коим является VB, ведь мы ранее устанавливали утилиту vagrant-utm
- Значит перепишем скрипты для улавливания выдаваемого DHCP ip адреса
![text](images/53.png)

- Теперь машины успешно загрузились
![text](images/54.png)

 - Были также неудачные подъемы manager-а связанные с кешированием предыдущих версий
 - Лечится:
 - `vagrant global-status --prune` и после `vagrant destroy -f`

 - Решение с динамическими IP НЕ ИДЕАЛЬНО.
 - В случае если при повторном vagrant up IP manager-а поменяется - кластер Sworm упадет. 
 - Так что в идеале либо прописать скрипты для автопроверки IP при каждом `vagrant up` через `run: "always"` либо настраивать статические IP.

- Проверим работу кластера
![text](images/55.png)

- Проверим успешно ли отработал скрипт по установке Docker а также версии
![text](images/56.png)

- Проверим наличие примонтированной папки services на каждой ноде
![text](images/57.png)

- Посмотрим ip адреса, которые получили машины по DHCP
![text](images/58.png)

- Заходим на manager и проверяем, что yml файл прописан корректно
![text](images/59.png)

- Запускаем стек
![text](images/60.png)

- Видим что сервисы запустились однако реплики созданы не были
![text](images/61.png)

- Видим, что по какой-то причине отсуствует образ gateway сервиса. Видимо воркеры не могут его скачать в отличие от manager-а
![text](images/62.png)

- Удалим стек `docker stack rm web-app`
- Попробуем запустить стек с прямым указанием флага на аутентификацию - передачу ключа другим нодам
- Чтобы Sworm отправил токены на воркеров 
- Но прежде зайдем на docker с manager-а
![text](images/63.png)

===
- Так как на Mac с M1 прослеживались множественные проблемы - было принято решение перейти на стацианарный компьютер - с x86_64 архитектурой 
- Синтаксис файлов остался прежним - был заменен только бокс `ubuntu/jammy64` и провайдер `vb`
- После чего при запуске получилось достичь статичности IP адресов 
![text](images/64.png)

- Тем не менее проблема с тем, что реплики не создаются осталась
- С помощью `docker service inspect web-app_gateway-service`
- Удалось выяснить, что Sworm неправильно видит образы -не по tag а по digest
![text](images/65.png)

- Но это не единственная проблема - docker жалуется на превышение колличества pull запросов
- При этом мы видим, что данное сообщение мы видим на воркере
- Нужно попробовать зайти на всех нодах под аккаунтом пользователя и повторить процедуру
![text](images/66.png)

- Однако это тоже не помогло - основная проблема - превышение pull лимитов с dockerhub
- Даже ожидание более 6 часов не помогло снятию лимитов. Поэтому придется загрузить образы напрямую в каждую ноду
![text](images/67.png)
![text](images/68.png)
![text](images/69.png)


======= 

- Что помогло в конечном варианте
- Во первых пришлось переписать Dockerfile - использовать для сборки и дальнейшего пуша на GitHub образы под AMD64
![text](images/70.png)

- Был создан новый аккаунт на DockerHub для избежания лимита `patrickmmm`
- А вот так выглядит итоговый файл yml для запуска с manager:
- Для postgres - сразу используем образ напрямую
- Для rabbitMQ нужна не alpine версия - тогда образ проще качается
- Выносит wait-for-it.sh из образов напрямую в compose файл - но на самом деле это непомогает в 100% случаях
- Ведь весь функционал depends on не доступен на Sworm - что ужасно, так как корректно все работает именно с healthcheck
- Падение контейнеров из-за ожидания postgres лучше всего лечится увеличением timeout а также количеством попыток
- Также init.sql был добавлен в общую папку для всех нод - так как болше не внутри запускаемого образа в yml файле
- Ранее это явно мешало его работе. Думаю что Образ внутри образа с init.sql внутри - не работает корректно 
- Бд просто не могла найти этот файл

```yml
version: "3.3"

services:
  postgres:
    image: postgres:14-alpine
    container_name: postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - /home/vagrant/shared/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - app-network
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  rabbitmq:
    image: rabbitmq:3-management
    container_name: rabbitmq
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    networks:
      - app-network
    ports:
      - "5672:5672"
      - "15672:15672"
    healthcheck:
      test: ["CMD", "rabbitmqctl", "status"]
      interval: 10s
      timeout: 5s
      retries: 5

  session-service:
    image: patrickmmm/session-service
    container_name: session-service
    depends_on:
      - postgres
    entrypoint:
      - "/app/wait-for-it.sh"
      - "postgres:5432"
      - "--"
      - "java"
      - "-jar"
      - "/app/app.jar"
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: users_db
      SERVER_PORT: 8081
    networks:
      - app-network
    ports:
      - "8081:8081"

  hotel-service:
    image: patrickmmm/hotel-service
    container_name: hotel-service
    depends_on:
      - postgres
    entrypoint:
      - "/app/wait-for-it.sh"
      - "postgres:5432"
      - "--"
      - "java"
      - "-jar"
      - "/app/app.jar"
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: hotels_db
      SERVER_PORT: 8082
    networks:
      - app-network

  payment-service:
    image: patrickmmm/payment-service
    container_name: payment-service
    depends_on:
      - postgres
    entrypoint:
      - "/app/wait-for-it.sh"
      - "postgres:5432"
      - "--"
      - "java"
      - "-jar"
      - "/app/app.jar"
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: payments_db
      SERVER_PORT: 8084
    networks:
      - app-network

  loyalty-service:
    image: patrickmmm/loyalty-service
    container_name: loyalty-service
    depends_on:
      - postgres
    entrypoint:
      - "/app/wait-for-it.sh"
      - "postgres:5432"
      - "--"
      - "java"
      - "-jar"
      - "/app/app.jar"
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: balances_db
      SERVER_PORT: 8085
    networks:
      - app-network

  report-service:
    image: patrickmmm/report-service
    container_name: report-service
    depends_on:
      - postgres
      - rabbitmq
    entrypoint:
      - "/app/wait-for-it.sh"
      - "postgres:5432"
      - "--"
      - "/app/wait-for-it.sh"
      - "rabbitmq:5672"
      - "--"
      - "java"
      - "-jar"
      - "/app/app.jar"
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: statistics_db
      RABBIT_MQ_HOST: rabbitmq
      RABBIT_MQ_PORT: 5672
      RABBIT_MQ_USER: guest
      RABBIT_MQ_PASSWORD: guest
      RABBIT_MQ_QUEUE_NAME: messagequeue
      RABBIT_MQ_EXCHANGE: messagequeue-exchange
      SERVER_PORT: 8086
    networks:
      - app-network

  booking-service:
    image: patrickmmm/booking-service
    container_name: booking-service
    depends_on:
      - postgres
      - rabbitmq
    entrypoint:
      - "/app/wait-for-it.sh"
      - "postgres:5432"
      - "--"
      - "/app/wait-for-it.sh"
      - "rabbitmq:5672"
      - "--"
      - "java"
      - "-jar"
      - "/app/app.jar"
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: reservations_db
      RABBIT_MQ_HOST: rabbitmq
      RABBIT_MQ_PORT: 5672
      RABBIT_MQ_USER: guest
      RABBIT_MQ_PASSWORD: guest
      RABBIT_MQ_QUEUE_NAME: messagequeue
      RABBIT_MQ_EXCHANGE: messagequeue-exchange
      HOTEL_SERVICE_HOST: hotel-service
      HOTEL_SERVICE_PORT: 8082
      PAYMENT_SERVICE_HOST: payment-service
      PAYMENT_SERVICE_PORT: 8084
      LOYALTY_SERVICE_HOST: loyalty-service
      LOYALTY_SERVICE_PORT: 8085
      SERVER_PORT: 8083
    networks:
      - app-network

  gateway-service:
    image: patrickmmm/gateway-service
    container_name: gateway-service
    depends_on:
      - postgres
      - rabbitmq
    entrypoint:
      - "/app/wait-for-it.sh"
      - "postgres:5432"
      - "--"
      - "/app/wait-for-it.sh"
      - "rabbitmq:5672"
      - "--"
      - "java"
      - "-jar"
      - "/app/app.jar"
    environment:
      SESSION_SERVICE_HOST: session-service
      SESSION_SERVICE_PORT: 8081
      HOTEL_SERVICE_HOST: hotel-service
      HOTEL_SERVICE_PORT: 8082
      BOOKING_SERVICE_HOST: booking-service
      BOOKING_SERVICE_PORT: 8083
      PAYMENT_SERVICE_HOST: payment-service
      PAYMENT_SERVICE_PORT: 8084
      LOYALTY_SERVICE_HOST: loyalty-service
      LOYALTY_SERVICE_PORT: 8085
      REPORT_SERVICE_HOST: report-service
      REPORT_SERVICE_PORT: 8086
      SERVER_PORT: 8087
    networks:
      - app-network
    ports:
      - "8087:8087"

networks:
  app-network:
    driver: overlay
    attachable: true

volumes:
  postgres_data:
```

- А вот так выглядит итоговый Vagranfile
- Мы перешли на VB - сети создаются корректно - так как официальный провайдер для Vagrant
- Но изначально перешли на Imac с чипом Intel для корректной работы архитектуры
- На ВСЕ ВМ передаем общую папку с ключами
- У нас была проблема с тем, что воркеры не поднимались корректно из-за того, что скрипт ожидания ключа
- Работает в цикле и я забыл передать общую папку на все ВМ
- Когда передал машины поднялись корректно 
- Папку с проектом оставляем только на менеджере что не принципиально
![text](images/73.png)

- Ну и итоговые скрины с создаными репликами
- Здесь наглядно видно, что не смотря на wait-for-it.sh некоторые контейнеры стартовали/падают ожидая БД
- Тем не менее и БД и например Rabbit уже робатают - инициализируется - ожидает БД
![text](images/71.png)

- В конченом счете после поднятия БД, работа остальных сервисов стабилизировалась - стек работает корректно
- Можем его останавливать и переходить к следующей части
![text](images/72.png)

- Полезные команды:

vagrant status	Показывает состояние всех виртуальных машин (running, poweroff, not created).
vagrant ssh <manager01/worker01/worker02>	Подключается по SSH к указанной машине.
vagrant global-status	Выводит список всех машин, управляемых Vagrant, с их ID и состоянием.
vagrant destroy -f	Принудительно удаляет все машины текущего проекта (освобождает ресурсы).


- Проверка кластера на менеджере
docker node ls	Показывает все ноды в кластере, их статус (Ready/Down), роль (Manager/Worker) и лидера.
docker node inspect <node>	Детальная информация о конкретной ноде (включая метки, ресурсы).
docker node ps <node>	Список задач, запущенных на указанной ноде.
docker swarm leave --force	Принудительно удаляет ноду из кластера (если нужно переподключить).

- Проверка стека сервисов
docker stack ls	Список всех развернутых стеков.
docker stack services <stack>	Список сервисов в стеке (альтернатива docker service ls с фильтром).
docker service ls	Все сервисы в кластере с указанием количества реплик и опубликованных портов.
docker stack ps <stack>	Детальный статус всех задач стека (на каких нодах, ошибки, состояние).
docker service ps <service>	Статус задач конкретного сервиса.
docker service ps --no-trunc <service>	То же, но с полными (необрезанными) сообщениями об ошибках.
docker service logs <service>	Логи контейнеров сервиса (удобно для отладки).
docker service logs -f <service>	Постоянно следить за логами в реальном времени.
docker service inspect <service>	Детальная конфигурация сервиса (включая образ, сети, реплики).
docker service update --force <service>	Принудительно перезапустить все задачи сервиса (например, если завис).

docker network ls	Список всех сетей (включая созданные для стека).
docker network inspect <network>	Просмотр деталей сети, подключенных сервисов.
docker network create -d overlay --attachable <name>	Создать оверлейную сеть вручную (для тестов).

docker image ls	Список локальных образов на текущей ноде.
docker pull <image>	Принудительно скачать образ (проверить доступность).
docker push <image>	Отправить образ в реестр.
docker login	Проверить авторизацию в Docker Hub (и залогиниться).
docker logout	Выйти из текущего аккаунта.
docker search <image>	Поиск образа на Docker Hub.

- Управление стеком
docker stack deploy -c docker-compose.yml <stack>	Развернуть новый стек или обновить существующий.
docker stack deploy --with-registry-auth -c docker-compose.yml <stack>	То же, но с передачей учётных данных на все ноды (для приватных образов).
docker stack rm <stack>	Полностью удалить стек (сервисы и сети, но не тома).
docker service scale <service>=<replicas>	Изменить количество реплик сервиса.

4) Настрой прокси на базе nginx для доступа к gateway service и session service по оверлейной сети. Сами gateway service и session service сделай недоступными напрямую.

- Удаляем ports у session-service и gate-way-service, чтобы сделать их недоступными извне
![text](images/74.png)

![text](images/75.png)

- Описываем работу nginx и путь до его конфига
![text](images/76.png)

- В общей папке для ВМ - shared добавляем файл конфига
![text](images/77.png)

- Копируем docker-compose.yml в shared
- cp ~/Desktop/Projects/vagrant_dir/src/docker-compose.yml ~/Desktop/Projects/vagrant_dir/shared/

- Теперь запускаем стек
![text](images/78.png)

- Проверяем с хоста работу сервиса - все работает
![text](images/79.png)

5) Прогони заготовленные тесты через Postman и удостоверься, что все они проходят успешно. В отчете отобрази результаты тестирования.

- Перекидываем файл с тестами в Postman - указываем порт 80 (nginx) и в качестве адреса - адрес менеджера 192.168.54.10
- Все тесты были успешно пройдены
![text](images/80.png)

6) Используя команды Docker, отобрази в отчете распределение контейнеров по узлам.

- Посмотрим распределение контейнером по узлам
![text](images/81.png)

7) Установи отдельным стеком Portainer внутри кластера. В отчете отобрази визуализацию распределения задач по узлам с помощью Portainer.

- Создаем на менеджере конфиг фалй для portainera
- Можно было реализовать это иначе - через запуск portainera через агента
- Однако в таком варианте стек не поднимался
![text](images/82.png)

- Запускаем стек после запущенного стека с сервисами
![text](images/84.png)

- Заходим на сервис через 9000 порт указанный в конфиге и смотреим информацию по стеку
![text](images/85.png)

![text](images/86.png)

![text](images/87.png)