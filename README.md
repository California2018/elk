# Домашнее задание к занятию "elk " - `Захаров Роман `



### Задание 1. Elasticsearch

> Установите и запустите Elasticsearch, после чего поменяйте параметр cluster_name на случайный.
> Приведите скриншот команды 'curl -X GET 'localhost:9200/_cluster/health?pretty', сделанной на сервере с установленным Elasticsearch. Где будет виден нестандартный cluster_name.

В связи с недоступностью официальных репозиториев, установка Elasticsearch (версия 8.11.3) была выполнена вручную через deb-пакет. В конфигурационном файле было изменено имя кластера и отключена базовая аутентификация для упрощения проверки.

**Выполненные действия:**
1.  Установка пакета: `sudo dpkg -i elasticsearch-8.11.3-amd64.deb`
2.  Настройка `/etc/elasticsearch/elasticsearch.yml`:
    ```yaml
    cluster.name: netology_test
    xpack.security.enabled: false
    ```
3.  Запуск службы: `sudo systemctl start elasticsearch`
4.  Проверка статуса кластера:
    ```bash
    curl -X GET 'localhost:9200/_cluster/health?pretty'
    ```



![](img/1.png)


### Задание 2. Kibana

> Установите и запустите Kibana.
> Приведите скриншот интерфейса Kibana на странице http://<ip вашего сервера>:5601/app/dev_tools#/console, где будет выполнен запрос GET /_cluster/health?pretty.

Произведена установка Kibana (версия 8.11.3) и настройка сетевого интерфейса для доступа к веб-консоли с внешней машины. Выполнен тестовый запрос к API кластера через инструмент Dev Tools.

**Выполненные действия:**
1.  Установка пакета: `sudo dpkg -i kibana-8.11.3-amd64.deb`
2.  Настройка `/etc/kibana/kibana.yml` (разрешение внешних подключений):
    ```yaml
    server.host: "0.0.0.0"
    ```
3.  Запуск службы: `sudo systemctl start kibana`
4.  Выполнение запроса `GET /_cluster/health?pretty` в консоли браузера.
![](img/2.png)



### Задание 3. Logstash

> Установите и запустите Logstash и Nginx. С помощью Logstash отправьте access-лог Nginx в Elasticsearch.
> Приведите скриншот интерфейса Kibana, на котором видны логи Nginx.

Был развернут веб-сервер Nginx и настроен конвейер сбора логов через Logstash. Logstash был сконфигурирован на чтение локального файла access.log и отправку данных в Elasticsearch.

**Выполненные действия:**
1.  Установка Nginx: `sudo apt install nginx`
2.  Установка Logstash (через deb-пакет): `sudo dpkg -i logstash-8.11.3-amd64.deb`
3.  Настройка прав доступа (добавление пользователя logstash в группу adm для чтения системных логов):
    ```bash
    sudo usermod -aG adm logstash
    ```
4.  Создание конфигурации пайплайна `/etc/logstash/conf.d/nginx.conf`:
    ```nginx
    input {
      file {
        path => "/var/log/nginx/access.log"
        start_position => "beginning"
      }
    }
    output {
      elasticsearch {
        hosts => ["localhost:9200"]
        index => "nginx-logs-%{+YYYY.MM.dd}"
      }
    }
    ```
5.  В Kibana создан Data View `nginx-logs-*` для отображения полученных данных.

![](img/3.png)


### Задание 4. Filebeat

> Установите и запустите Filebeat. Переключите поставку логов Nginx с Logstash на Filebeat.
> Приведите скриншот интерфейса Kibana, на котором видны логи Nginx, которые были отправлены через Filebeat.

Для оптимизации процесса сбора логов был произведен переход на легковесный агент Filebeat. Служба Logstash была остановлена, а Filebeat настроен на чтение тех же файлов журналов Nginx и прямую отправку в Elasticsearch.

**Выполненные действия:**
1.  Остановка Logstash: `sudo systemctl stop logstash`
2.  Установка Filebeat (через deb-пакет): `sudo dpkg -i filebeat-8.11.3-amd64.deb`
3.  Настройка конфигурации `/etc/filebeat/filebeat.yml`:
    ```yaml
    filebeat.inputs:
    - type: filestream
      id: my-filestream-id
      enabled: true
      paths:
        - /var/log/nginx/access.log
    
    output.elasticsearch:
      hosts: ["localhost:9200"]
    ```
4.  Запуск службы: `sudo systemctl start filebeat`
5.  В Kibana создан Data View `filebeat-*` для просмотра новых данных.

![](img/4.png)






