# Бенчмарк кэширования на базе World (Hibernate 7 + MySQL 8.4 + Redis 8.2)

Финальный проект модуля JavaRush University, адаптированный под актуальные версии зависимостей и запуск в Docker.
Выгружает данные таблицы `world` через Hibernate ORM, сокращает N+1 запросы, кэширует денормализованные DTO `CityCountry` в Redis в виде JSON и сравнивает время чтения с MySQL.

## Стек
- Java, Maven
- Hibernate ORM 7.4.x (`jakarta.persistence`)
- MySQL 8.4 (`mysql-connector-j`)
- Redis 8.2-alpine (`lettuce-core`)
- P6Spy (логирование SQL через `spy.properties`)
- Jackson (`ObjectMapper`)

## Оптимизация запросов (P6Spy)
- До тюнинга (отдельные подгрузки по странам): ~249–250 запросов
- После `FetchType.LAZY` на `Country.city` и `join fetch c.languages` в `CountryDAO.getAll()`: 11 запросов (1 страны с языками, 1 подсчёт количества, 9 батчей городов)

## Быстрый старт
1. Поднять MySQL и Redis:
   ```bash
   docker compose up -d
2. Залить дамп world в базу world.
3. Запустить com.javarush.Main из IDE или через Maven.

## Заметки
Для локального стенда используются дефолтные параметры (root / root); при необходимости они переопределяются переменными окружения.
Итоговые миллисекунды зависят от прогрева JVM, сериализации и ресурсов контейнеров.
