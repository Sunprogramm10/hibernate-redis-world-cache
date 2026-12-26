# World Caching Benchmark (Hibernate 7 + MySQL 8.4 + Redis 8.2)

Учебный проект (итоговое задание модуля JavaRush University), адаптированный под актуальные версии зависимостей и запуск в Docker.

Приложение выгружает данные базы `world` через Hibernate ORM, устраняет проблему N+1, кэширует денормализованные DTO (`CityCountry`) в Redis в формате JSON и сравнивает скорость чтения одних и тех же записей из Redis и MySQL.

## Стек
- **Java** + **Maven**
- **Hibernate ORM 7.4.x** (`jakarta.persistence`)
- **MySQL 8.4** (`mysql-connector-j`)
- **Redis 8.2-alpine** (`lettuce-core`)
- **P6Spy** (логирование и подсчёт SQL-запросов через `spy.properties`)
- **Jackson** (`ObjectMapper` для сериализации в JSON)
- **Docker Compose**

## Структура проекта
- `src/main/java/com/javarush/Main.java` — точка входа, трансформация данных, запись в Redis и бенчмарк
- `src/main/java/com/javarush/dao/` — слой доступа к данным (`CityDAO`, `CountryDAO`)
- `src/main/java/com/javarush/domain/` — сущности БД (`City`, `Country`, `CountryLanguage`, `Continent`)
- `src/main/java/com/javarush/redis/` — DTO для кэша (`CityCountry`, `Language`)
- `src/resources/world.sql` — SQL-дамп базы `world`
- `compose.yaml` — конфигурация контейнеров MySQL и Redis

## Оптимизация запросов (по логам P6Spy)
- **До оптимизации:** ~249–250 SQL-запросов (города грузились батчами по 500, а страны и их связи подтягивались отдельно).
- **После оптимизации:** 11 SQL-запросов за счёт `FetchType.LAZY` на связи `Country.city` и `join fetch c.languages` в `CountryDAO.getAll()` (1 запрос стран с языками, 1 `count`, 9 батчей городов).

## Результаты локального замера
Чтение 10 случайных записей по `id` (с десериализацией JSON на стороне Redis):
- **Redis:** `174 ms`
- **MySQL:** `244 ms`

*(Цифры зависят от прогрева JVM, накладных расходов `ObjectMapper` и ресурсов локальных контейнеров.)*

## Быстрый старт

### 1. Поднять MySQL и Redis
```powershell
docker compose up -d
docker compose ps
```

### 2. Загрузить дамп базы `world`
Из корня проекта в PowerShell:
```powershell
Get-Content .\src\resources\world.sql -Raw | docker exec -i mysql mysql -uroot -proot world
```

Проверить, что данные загрузились (должно быть 4079 городов):
```powershell
docker exec -i mysql mysql -uroot -proot -e "USE world; SELECT COUNT(*) FROM city;"
```

### 3. Запустить приложение
Запустите `com.javarush.Main` из IntelliJ IDEA.

## Заметки
- В `compose.yaml` и коде заданы локальные значения по умолчанию (`root` / `root`) — для любого нелокального окружения их следует переопределять через переменные окружения (`DB_URL`, `DB_USER`, `DB_PASSWORD`, `MYSQL_ROOT_PASSWORD`).
- Остановка контейнеров: `docker compose down` (с удалением томов: `docker compose down -v`).
