# Elastic Stack (ELK) Docker Compose

Простая и удобная локальная установка **Elasticsearch + Kibana + Logstash + Filebeat** с помощью Docker Compose.

## Требования

- Docker и Docker Compose
- Linux-хост (рекомендуется)
- Минимум 4 ГБ свободной оперативной памяти

## Предварительная настройка хоста (обязательно!)

Перед первым запуском выполните команду:

```bash
sudo sysctl -w vm.max_map_count=262144
```
Чтобы сделать изменение постоянным, добавьте строку в /etc/sysctl.conf:

```
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```
Подробнее: официальная документация Elasticsearch
Структура проекта

Запуск стека
```Bash
docker compose up -d
```
Или (если используете старую версию Docker Compose):

```Bash
docker-compose up -d
```
3. Ожидайте запуска

Elasticsearch кластер поднимется через 20–60 секунд
Kibana станет доступна через 1–2 минуты

Доступные сервисы
- kibana
http://127.0.0.1:5601
- Web-интерфейсElasticsearch 
http://127.0.0.1:9200
- Hot + Warm ноды
- Logstash
 * 5044 (Beats input)
 * 5046 (другой)—
- Filebeat—Собирает логи Docker-контейнеров


# Просмотр логов всех сервисов
``docker compose logs -f``

# Просмотр логов конкретного сервиса
```
docker compose logs -f elasticsearch
docker compose logs -f kibana
docker compose logs -f filebeat
```



# Остановка стека
```
docker compose stop 
docker compose down
```

# Остановка + удаление volumes (удаление данных Elasticsearch!)
```
docker compose down -v
```
Проверка работоспособности

# Проверить кластер Elasticsearch
```
curl -X GET "localhost:9200/_cat/health?v=true"
```
# Проверить узлы
```
curl -X GET "localhost:9200/_cat/nodes?v=true"
```
# Особенности конфигурации

## Два узла Elasticsearch:
- es-hot — data_hot, data_content, master
- es-warm — data_warm, master

 * Security отключён (xpack.security.enabled=false)
* Machine Learning отключён
* Низкие требования к памяти (512 МБ на ноду Elasticsearch, 256 МБ на Logstash)
* Watermarks дискового пространства подняты (95%/98%/99%)

# Примечания

* Все данные Elasticsearch хранятся в именованных volume data01 и data02
* Filebeat настроен на сбор логов всех Docker-контейнеров
* Пример приложения some_application можно использовать для генерации тестовых логов


![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

проверяем
![alt text](image-4.png)
![alt text](image-5.png)