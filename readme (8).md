# Самостоятельная работа №5

## Методы описания схем баз данных в современных СУБД. Структуры данных СУБД

**СУБД:** PostgreSQL\
**Охват:** варианты 1--30\
**Подход:** для каждого варианта приведены краткий анализ проблемы, SQL
DDL, пример использования (где он помогает понять решение) и обоснование
выбора структуры данных.

> Скрипты вариантов независимы друг от друга. Их следует выполнять
> отдельно в тестовой базе данных, а не запускать все подряд одним
> скриптом: некоторые варианты создают типы, расширения и таблицы с
> одинаковыми именами. Для выполнения нужны права на создание таблиц,
> схем и, в отдельных вариантах, расширений.

------------------------------------------------------------------------

## Вариант 1. Единый домен для телефонных номеров

### Проблема и недостатки

Поле `VARCHAR(50)` принимает практически любой текст. В разных таблицах
могут появляться номера в несовместимых форматах, буквы и произвольные
подписи. Если копировать `CHECK` в десять таблиц, правила придется
поддерживать в десяти местах.

### Решение

``` sql
CREATE DOMAIN phone_ru AS VARCHAR(12)
    CHECK (VALUE ~ '^\+7[0-9]{10}$');

CREATE TABLE clients (
    client_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(120) NOT NULL,
    phone phone_ru NOT NULL UNIQUE
);

CREATE TABLE couriers (
    courier_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(120) NOT NULL,
    work_phone phone_ru NOT NULL
);

-- Корректный номер:
INSERT INTO clients (full_name, phone)
VALUES ('Иванов И.И.', '+79001112233');

-- Некорректный формат: PostgreSQL отклонит запись.
-- INSERT INTO clients (full_name, phone)
-- VALUES ('Петров П.П.', '89001112233');
```

### Обоснование

`DOMAIN` задает единое правило проверки на уровне СУБД. Его можно
использовать во многих таблицах, поэтому формат не зависит от того,
какое приложение выполняет запись. Домен в этом примере предназначен
именно для российских номеров в формате `+7` и десять цифр; для
международных номеров потребуется отдельное правило или более общий
домен.

------------------------------------------------------------------------

## Вариант 2. Замена JSON на JSONB и создание GIN-индекса

### Проблема и недостатки

Тип `JSON` сохраняет исходный текст JSON. Для частого поиска по ключам и
значениям он менее удобен: для него нельзя использовать GIN-индекс так
же, как для `JSONB`. Поиск может приводить к последовательному просмотру
строк.

### Решение

``` sql
CREATE TABLE products (
    product_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    characteristics JSONB NOT NULL
);

CREATE INDEX idx_products_characteristics_gin
    ON products USING GIN (characteristics);

INSERT INTO products (name, characteristics)
VALUES
('Телефон', '{"brand": "Example", "memory": 256, "color": "black"}');

-- Найти товары, у которых brand = Example.
SELECT *
FROM products
WHERE characteristics @> '{"brand": "Example"}'::jsonb;
```

### Обоснование

`JSONB` хранит JSON в разобранном бинарном представлении: пробелы и
исходный порядок ключей не сохраняются, зато данные удобнее обрабатывать
и индексировать. GIN-индекс ускоряет поиск по содержимому документа.
Если приложению принципиально важно сохранять исходный текст JSON без
изменений, это отдельный аргумент в пользу `JSON`.

------------------------------------------------------------------------

## Вариант 3. Запрет пересекающихся бронирований с DATERANGE и EXCLUDE

### Проблема и недостатки

При хранении дат в двух независимых столбцах приложение может случайно
создать две брони одного номера на пересекающиеся даты. Проверка только
в коде ненадежна: параллельные запросы могут одновременно пройти
проверку.

### Решение

``` sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE bookings (
    booking_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room_id INT NOT NULL,
    stay_period DATERANGE NOT NULL,
    CHECK (NOT isempty(stay_period)),
    EXCLUDE USING GIST (
        room_id WITH =,
        stay_period WITH &&
    )
);

-- Диапазон включает дату заезда и не включает дату выезда.
INSERT INTO bookings (room_id, stay_period)
VALUES (101, daterange(DATE '2026-12-20', DATE '2026-12-25', '[)'));

-- Пересекающаяся бронь того же номера будет отклонена.
-- INSERT INTO bookings (room_id, stay_period)
-- VALUES (101, daterange(DATE '2026-12-23', DATE '2026-12-27', '[)'));
```

### Обоснование

`DATERANGE` представляет период как единое значение. Ограничение
`EXCLUDE USING GIST` запрещает строки, у которых одновременно совпадает
`room_id` и пересекаются периоды (`&&`). Расширение `btree_gist`
добавляет GiST-поддержку сравнения целочисленного идентификатора.
Полуоткрытый интервал `[)` позволяет одной брони заканчиваться в день,
когда начинается следующая.

------------------------------------------------------------------------

## Вариант 4. ENUM для статуса заказа

### Проблема и недостатки

`VARCHAR(20)` допускает разные написания одного статуса: `Paid`, `paid`,
`оплачен`. Это усложняет фильтрацию и может приводить к ошибкам
бизнес-логики.

### Решение

``` sql
CREATE TYPE order_status AS ENUM (
    'new',
    'processing',
    'paid',
    'shipped',
    'cancelled'
);

CREATE TABLE orders (
    order_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    status order_status NOT NULL DEFAULT 'new'
);

INSERT INTO orders (status) VALUES ('paid');

-- Значение, которого нет в ENUM, будет отклонено.
-- INSERT INTO orders (status) VALUES ('оплачен');
```

### Обоснование

`ENUM` разрешает только заранее объявленные значения, поэтому опечатки и
альтернативные написания не попадут в столбец. Тип подходит для
небольшого и относительно стабильного набора статусов. Недостаток:
добавлять и переименовывать значения сложнее, чем изменять строки в
таблице-справочнике; порядок значений ENUM также является частью типа.
Если набор статусов часто меняется или зависит от настроек, лучше
использовать справочник.

------------------------------------------------------------------------

## Вариант 5. Разделение объектов по схемам и настройка прав

### Проблема и недостатки

Все таблицы находятся в `public`. Объекты разных модулей смешаны, а
выдача прав становится сложнее: доступ к одному модулю может случайно
открыть объекты другого.

### Решение

``` sql
CREATE SCHEMA accounting;
CREATE SCHEMA hr;
CREATE SCHEMA warehouse;

CREATE TABLE accounting.invoices (
    invoice_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount NUMERIC(12, 2) NOT NULL
);

CREATE TABLE hr.employees (
    employee_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name TEXT NOT NULL
);

CREATE TABLE warehouse.items (
    item_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    item_name TEXT NOT NULL
);

-- Роли accounting_user, hr_user и warehouse_user
-- должны быть предварительно созданы администратором.
GRANT USAGE ON SCHEMA accounting TO accounting_user;
GRANT SELECT, INSERT, UPDATE ON accounting.invoices TO accounting_user;

GRANT USAGE ON SCHEMA hr TO hr_user;
GRANT SELECT, INSERT, UPDATE ON hr.employees TO hr_user;

GRANT USAGE ON SCHEMA warehouse TO warehouse_user;
GRANT SELECT, INSERT, UPDATE ON warehouse.items TO warehouse_user;
```

### Обоснование

Схемы позволяют логически разделить объекты одной базы данных. `USAGE`
дает роли возможность обращаться к объектам схемы по имени, но само по
себе не предоставляет права на чтение или изменение таблиц. Поэтому
права на схему и права на таблицы выдаются отдельно. В реальной системе
следует также настроить права на последовательности/identity при
необходимости и права по умолчанию для будущих объектов.

------------------------------------------------------------------------

## Вариант 6. Вычисляемая сумма позиции заказа

### Проблема и недостатки

Если `total` обновляется приложением отдельно от `price` и `qty`,
значения могут разойтись. Разные части приложения могут по-разному
рассчитывать сумму.

### Решение

``` sql
CREATE TABLE order_items (
    item_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_name TEXT NOT NULL,
    price NUMERIC(12, 2) NOT NULL CHECK (price >= 0),
    qty INT NOT NULL CHECK (qty > 0),
    total NUMERIC(14, 2)
        GENERATED ALWAYS AS (price * qty) STORED
);

INSERT INTO order_items (product_name, price, qty)
VALUES ('Клавиатура', 2500.00, 2);

SELECT product_name, price, qty, total
FROM order_items;
```

### Обоснование

`GENERATED ALWAYS AS (...) STORED` поручает вычисление значения
PostgreSQL. Приложение не может случайно записать в `total` неправильную
сумму. Значение хранится в таблице и пересчитывается при изменении
исходных полей. Для денежных значений используется `NUMERIC`, а не
`FLOAT`.

------------------------------------------------------------------------

## Вариант 7. UUID вместо предсказуемого внешнего идентификатора

### Проблема и недостатки

Последовательные значения `SERIAL` легко угадываются. Если идентификатор
профиля используется в URL, пользователь может попробовать подставить
соседний номер.

### Решение

``` sql
CREATE TABLE users (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    public_id UUID NOT NULL UNIQUE DEFAULT gen_random_uuid(),
    full_name TEXT NOT NULL
);

INSERT INTO users (full_name)
VALUES ('Анна Иванова')
RETURNING user_id, public_id;
```

### Обоснование

`UUID` дает практически непредсказуемый внешний идентификатор и не
раскрывает последовательность создания записей. Внутренний `BIGINT`
можно оставить для компактных связей и удобной сортировки. UUID занимает
больше места, чем BIGINT, и может быть менее эффективен для индексов.
Важно: UUID не заменяет авторизацию. Сервер все равно обязан проверять,
имеет ли пользователь право просматривать конкретный профиль.

------------------------------------------------------------------------

## Вариант 8. Специализированные типы INET и CIDR для IP-адресов

### Проблема и недостатки

`VARCHAR(45)` хранит IP-адрес как обычный текст. СУБД не может
полноценно использовать специальные операции для проверки принадлежности
адресу к подсети.

### Решение

``` sql
CREATE TABLE client_connections (
    connection_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    client_ip INET NOT NULL,
    allowed_network CIDR
);

INSERT INTO client_connections (client_ip, allowed_network)
VALUES ('192.168.1.25', '192.168.1.0/24');

-- Найти подключения из указанной подсети.
SELECT *
FROM client_connections
WHERE client_ip <<= INET '192.168.1.0/24';

-- Проверить, входит ли адрес в сохраненную сеть.
SELECT client_ip, allowed_network,
       client_ip <<= allowed_network AS is_inside_network
FROM client_connections;
```

### Обоснование

`INET` предназначен для IP-адреса узла и может хранить маску сети.
`CIDR` предназначен для сетевого адреса с префиксом. PostgreSQL
проверяет корректность значения и предоставляет операторы работы с
подсетями. Это надежнее и удобнее, чем сравнение текстовых строк.

------------------------------------------------------------------------

## Вариант 9. Массив тегов и GIN-индекс

### Проблема и недостатки

Строка вида `sql,db,pg` не хранит отдельные теги как самостоятельные
элементы. Поиск через `LIKE` может находить частичные совпадения и плохо
масштабируется.

### Решение

``` sql
CREATE TABLE articles (
    article_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    tags TEXT[] NOT NULL DEFAULT '{}'
);

CREATE INDEX idx_articles_tags_gin
    ON articles USING GIN (tags);

INSERT INTO articles (title, tags)
VALUES ('Работа с PostgreSQL', ARRAY['sql', 'db', 'pg']);

-- Найти статьи, содержащие тег sql.
SELECT *
FROM articles
WHERE tags @> ARRAY['sql'];
```

### Обоснование

`TEXT[]` хранит теги отдельными элементами массива. Оператор `@>`
проверяет наличие заданных элементов, а GIN-индекс ускоряет такие
запросы. Для сложной системы тегов, где у тега есть описание, категория
и другие атрибуты, лучше создать отдельную таблицу тегов и таблицу связи
многие-ко-многим.

------------------------------------------------------------------------

## Вариант 10. NUMERIC вместо FLOAT для денежных сумм

### Проблема и недостатки

`FLOAT` и `REAL` используют двоичное представление чисел с плавающей
точкой. Многие десятичные дроби нельзя представить в нем точно, поэтому
после вычислений могут появляться небольшие ошибки округления.

### Решение

``` sql
CREATE TABLE payments (
    payment_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount NUMERIC(15, 2) NOT NULL CHECK (amount >= 0),
    paid_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO payments (amount)
VALUES (1250.50), (99.99);

SELECT SUM(amount) AS total_amount
FROM payments;
```

### Обоснование

`NUMERIC(15, 2)` хранит десятичные значения с заданной точностью и двумя
знаками после запятой. Это подходит для денежных сумм, где важна
точность. `FLOAT` лучше применять для научных и инженерных расчетов, в
которых допустима погрешность.

------------------------------------------------------------------------

## Вариант 11. TIMESTAMPTZ для событий международного сервиса

### Проблема и недостатки

`TIMESTAMP` без часового пояса не содержит сведений о временной зоне.
Одинаковое значение может быть ошибочно истолковано как местное время
разных филиалов.

### Решение

``` sql
CREATE TABLE events (
    event_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_name TEXT NOT NULL,
    event_time TIMESTAMPTZ NOT NULL
);

-- Значение с явным смещением часового пояса.
INSERT INTO events (event_name, event_time)
VALUES ('Создание заказа', TIMESTAMPTZ '2026-12-17 10:00:00+03');

-- Отображение времени в выбранной временной зоне.
SELECT event_name,
       event_time AT TIME ZONE 'Europe/Amsterdam' AS amsterdam_time
FROM events;
```

### Обоснование

`TIMESTAMPTZ` приводит введенное время к единому моменту времени
(внутренне хранит его в UTC), а при выводе отображает с учетом настройки
часового пояса текущего соединения. Само название зоны не сохраняется
как отдельное поле. Если нужно помнить исходную зону пользователя или
филиала, ее следует хранить дополнительно, например в столбце `TEXT`.

------------------------------------------------------------------------

## Вариант 12. TSTZRANGE для временного промежутка сбоя

### Проблема и недостатки

Если начало и конец сбоя хранятся отдельно, проверка того, попадает ли
момент времени в период, становится более громоздкой. Также нужно
самостоятельно следить за корректностью границ.

### Решение

``` sql
CREATE TABLE logs (
    log_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    incident_period TSTZRANGE NOT NULL,
    description TEXT NOT NULL,
    CHECK (NOT isempty(incident_period))
);

INSERT INTO logs (incident_period, description)
VALUES (
    tstzrange(
        TIMESTAMPTZ '2026-12-17 10:00:00+00',
        TIMESTAMPTZ '2026-12-17 10:15:00+00',
        '[)'
    ),
    'Сбой сервиса'
);

-- Проверить, происходил ли сбой в указанный момент.
SELECT *
FROM logs
WHERE incident_period @> TIMESTAMPTZ '2026-12-17 10:05:00+00';

-- Индекс для ускорения поиска по диапазонам.
CREATE INDEX idx_logs_incident_period_gist
    ON logs USING GIST (incident_period);
```

### Обоснование

`TSTZRANGE` представляет промежуток времени с часовыми поясами. Оператор
`@>` проверяет, входит ли момент времени в диапазон. GiST-индекс может
ускорить поиск по диапазонам. В примере используется интервал `[)`:
начало включено, конец не включен.

------------------------------------------------------------------------

## Вариант 13. Защита email от дубликатов без учета регистра

### Проблема и недостатки

Обычное текстовое сравнение различает `Admin@x.ru` и `admin@x.ru`.
Поэтому уникальное ограничение на исходное значение не всегда
предотвращает дубликаты с разным регистром.

### Решение

``` sql
CREATE TABLE employees (
    employee_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT NOT NULL
);

CREATE UNIQUE INDEX uq_employees_email_lower
    ON employees (LOWER(email));

INSERT INTO employees (email)
VALUES ('Admin@example.com');

-- Такая вставка будет отклонена уникальным индексом.
-- INSERT INTO employees (email)
-- VALUES ('admin@example.com');

-- Поиск без учета регистра.
SELECT *
FROM employees
WHERE LOWER(email) = LOWER('ADMIN@example.com');
```

### Обоснование

Функциональный уникальный индекс обеспечивает уникальность результата
`LOWER(email)`. Это решение не требует расширений. Альтернативный
вариант --- тип `CITEXT` из расширения `citext`, который выполняет
регистронезависимые сравнения. В любом случае формат и корректность
адреса электронной почты при необходимости следует проверять отдельно.

------------------------------------------------------------------------

## Вариант 14. Проверка структуры JSONB через CHECK

### Проблема и недостатки

Сам тип `JSONB` допускает пустые объекты и документы без обязательного
ключа `version`. Из-за этого приложение может получить конфигурацию,
которую не сможет обработать.

### Решение

``` sql
CREATE TABLE configs (
    config_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    settings JSONB NOT NULL,
    CHECK (
        jsonb_typeof(settings) = 'object'
        AND settings ? 'version'
        AND jsonb_typeof(settings -> 'version') = 'string'
    )
);

INSERT INTO configs (settings)
VALUES ('{"version": "1.0", "theme": "dark"}'::jsonb);

-- Будет отклонено: ключа version нет.
-- INSERT INTO configs (settings)
-- VALUES ('{"theme": "dark"}'::jsonb);

-- Будет отклонено: version имеет числовой тип.
-- INSERT INTO configs (settings)
-- VALUES ('{"version": 1}'::jsonb);
```

### Обоснование

`CHECK` гарантирует, что в столбце находится JSON-объект, обязательный
ключ `version` присутствует, а его значение является строкой. Проверка
выполняется при каждой вставке и модификации строки. Если требуется
контролировать больше полей и сложные правила, их можно добавить в
ограничение или проверять отдельной функцией.

------------------------------------------------------------------------

## Вариант 15. GENERATED ALWAYS AS IDENTITY вместо SERIAL

### Проблема и недостатки

`SERIAL` --- удобная конструкция PostgreSQL, которая создает
целочисленный столбец, последовательность и значение по умолчанию.
Однако явное значение ID можно передать при вставке. Для современного
декларативного описания и более строгого контроля лучше использовать
`IDENTITY`.

### Решение

``` sql
CREATE TABLE customers (
    customer_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name TEXT NOT NULL
);

INSERT INTO customers (full_name)
VALUES ('Ольга Смирнова');

-- Ручная вставка ID запрещена по умолчанию.
-- INSERT INTO customers (customer_id, full_name)
-- VALUES (100, 'Тест');

-- Для специальной административной операции можно явно разрешить
-- передачу значения через OVERRIDING SYSTEM VALUE.
-- INSERT INTO customers (customer_id, full_name)
-- OVERRIDING SYSTEM VALUE
-- VALUES (100, 'Импортированная запись');
```

### Обоснование

`GENERATED ALWAYS AS IDENTITY` является стандартным SQL-механизмом
автоназначения идентификатора и по умолчанию не позволяет передавать
произвольное значение. `SERIAL` --- специфичная для PostgreSQL
сокращенная конструкция на основе последовательности. `IDENTITY` не
отменяет необходимости управлять последовательностью при импорте данных
и не заменяет первичный ключ.

------------------------------------------------------------------------

## Вариант 16. Иерархия категорий с расширением LTREE

### Проблема и недостатки

Для дерева категорий обычная связь `parent_id` требует рекурсивных
запросов при поиске всех потомков на большой глубине. Для частых
запросов по целым ветвям дерева можно использовать путь.

### Решение

``` sql
CREATE EXTENSION IF NOT EXISTS ltree;

CREATE TABLE catalog_categories (
    category_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    path LTREE NOT NULL UNIQUE
);

CREATE INDEX idx_catalog_categories_path_gist
    ON catalog_categories USING GIST (path);

INSERT INTO catalog_categories (name, path)
VALUES
    ('Электроника', 'electronics'),
    ('Телефоны', 'electronics.phones'),
    ('Смартфоны', 'electronics.phones.smartphones');

-- Найти категорию и всех ее потомков.
SELECT *
FROM catalog_categories
WHERE path <@ 'electronics.phones'::ltree;
```

### Обоснование

`LTREE` хранит путь из меток, разделенных точками. Оператор `<@`
выбирает узлы, путь которых находится внутри указанной ветви.
GiST-индекс ускоряет поиск по дереву. Метки пути должны соответствовать
требованиям `ltree` и не должны содержать произвольные пробелы. При
переносе категории в другую ветвь нужно обновить пути ее потомков. Для
частых изменений дерева может быть удобнее классическая модель с
`parent_id`.

------------------------------------------------------------------------

## Вариант 17. Хранение координат с проверкой диапазонов

### Проблема и недостатки

Координаты в `VARCHAR` хранятся как текст. СУБД не может надежно
проверить, что широта и долгота являются числами допустимого диапазона,
а математические вычисления требуют преобразований.

### Решение

``` sql
CREATE TABLE delivery_points (
    point_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    latitude NUMERIC(9, 6) NOT NULL
        CHECK (latitude BETWEEN -90 AND 90),
    longitude NUMERIC(9, 6) NOT NULL
        CHECK (longitude BETWEEN -180 AND 180)
);

INSERT INTO delivery_points (latitude, longitude)
VALUES (55.755800, 37.617300);

SELECT *
FROM delivery_points;
```

### Обоснование

`NUMERIC(9,6)` хранит координаты как числовые значения с шестью знаками
после запятой. Ограничения `CHECK` запрещают значения за пределами
допустимых диапазонов широты и долготы. Такой вариант прост и подходит
для хранения координат. Для географических запросов, расстояний и
пространственных индексов лучше использовать PostGIS с типом `GEOGRAPHY`
или подходящий пространственный тип.

------------------------------------------------------------------------

## Вариант 18. BYTEA для бинарного SHA-256

### Проблема и недостатки

Шестнадцатеричная строка SHA-256 содержит 64 символа, хотя сам хэш
занимает 32 байта. Хранение текстового представления требует больше
места и дополнительного преобразования при сравнении с бинарным хэшем.

### Решение

``` sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE documents (
    document_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    file_name TEXT NOT NULL,
    sha256_hash BYTEA NOT NULL
        CHECK (octet_length(sha256_hash) = 32)
);

-- digest возвращает бинарный результат SHA-256.
INSERT INTO documents (file_name, sha256_hash)
VALUES ('report.pdf', digest('example file content', 'sha256'));

SELECT document_id, file_name, encode(sha256_hash, 'hex') AS sha256_hex
FROM documents;
```

### Обоснование

`BYTEA` хранит бинарные данные. SHA-256 имеет длину 256 бит, то есть 32
байта. Ограничение `octet_length(...) = 32` не позволяет записать хэш
неправильной длины. Для показа хэша в привычном шестнадцатеричном виде
используется `encode`. Расширение `pgcrypto` в примере нужно для
вычисления хэша функцией `digest`.

------------------------------------------------------------------------

## Вариант 19. Таблица-справочник вместо ENUM для стран

### Проблема и недостатки

Список стран содержит много записей и может расширяться. Для страны
часто нужны дополнительные атрибуты: код валюты, название, регион и
другие данные. `ENUM` неудобен для таких связей и расширяемых справочных
сведений.

### Решение

``` sql
CREATE TABLE currencies (
    currency_code CHAR(3) PRIMARY KEY,
    currency_name TEXT NOT NULL
);

CREATE TABLE countries (
    country_code CHAR(2) PRIMARY KEY,
    country_name TEXT NOT NULL,
    currency_code CHAR(3) NOT NULL
        REFERENCES currencies (currency_code)
);

INSERT INTO currencies (currency_code, currency_name)
VALUES ('EUR', 'Евро'), ('USD', 'Доллар США');

INSERT INTO countries (country_code, country_name, currency_code)
VALUES ('NL', 'Нидерланды', 'EUR'),
       ('US', 'Соединенные Штаты', 'USD');

SELECT c.country_code, c.country_name, cur.currency_name
FROM countries AS c
JOIN currencies AS cur
    ON cur.currency_code = c.currency_code;
```

### Обоснование

Таблица-справочник позволяет добавлять и изменять страны обычными
операциями `INSERT` и `UPDATE`. В ней можно хранить дополнительные
атрибуты и связывать страну с валютой через внешний ключ. Для большого и
изменяемого списка это гибче, чем `ENUM`. Коды стран и валют в реальной
системе следует брать из согласованного справочника стандартов.

------------------------------------------------------------------------

## Вариант 20. UNLOGGED TABLE для некритичных сессий

### Проблема и недостатки

Таблица сессий может часто обновляться. Если данные можно восстановить
или пользователь может создать сессию заново, полное журналирование
каждой операции может создавать лишнюю нагрузку на WAL.

### Решение

``` sql
CREATE UNLOGGED TABLE sessions (
    session_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id BIGINT NOT NULL,
    session_data JSONB NOT NULL DEFAULT '{}'::jsonb,
    expires_at TIMESTAMPTZ NOT NULL
);

INSERT INTO sessions (user_id, session_data, expires_at)
VALUES (
    10,
    '{"language": "ru"}',
    CURRENT_TIMESTAMP + INTERVAL '1 day'
);
```

### Обоснование и риски

`UNLOGGED` уменьшает объем WAL для операций с таблицей и может повысить
скорость записи. Но содержимое такой таблицы не защищено от потери при
аварийном завершении PostgreSQL: после восстановления после сбоя она
автоматически очищается. Такие таблицы не реплицируются на резервные
серверы через потоковую репликацию. Поэтому `UNLOGGED` подходит только
для временных и восстанавливаемых данных. Для важных сессий, токенов или
данных, которые нельзя терять, следует использовать обычную
журналируемую таблицу.

------------------------------------------------------------------------

## Вариант 21. Ограничение остатков и вместимости склада

### Проблема и недостатки

Без ограничений в таблицу можно записать отрицательный остаток или
количество товара, превышающее вместимость полки. Если одинаковое
правило требуется в нескольких таблицах, его полезно вынести в домен.

### Решение

``` sql
CREATE DOMAIN nonnegative_int AS INTEGER
    CHECK (VALUE >= 0);

CREATE TABLE warehouse_shelves (
    shelf_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    shelf_name TEXT NOT NULL,
    stock_qty nonnegative_int NOT NULL DEFAULT 0,
    capacity nonnegative_int NOT NULL,
    CHECK (stock_qty <= capacity)
);

INSERT INTO warehouse_shelves (shelf_name, stock_qty, capacity)
VALUES ('A-01', 20, 100);

-- Отрицательное значение будет отклонено доменом.
-- INSERT INTO warehouse_shelves (shelf_name, stock_qty, capacity)
-- VALUES ('A-02', -1, 100);

-- Остаток больше вместимости будет отклонен CHECK таблицы.
-- INSERT INTO warehouse_shelves (shelf_name, stock_qty, capacity)
-- VALUES ('A-03', 120, 100);
```

### Обоснование

Домен `nonnegative_int` централизует проверку неотрицательного значения
и может повторно использоваться в разных таблицах. Ограничение
`CHECK (stock_qty <= capacity)` сравнивает два столбца, поэтому
размещается на уровне таблицы. Домен подходит для правила одного
значения, а табличный `CHECK` --- для правила, зависящего от нескольких
столбцов.

------------------------------------------------------------------------

## Вариант 22. Универсальная таблица аудита с JSONB

### Проблема и недостатки

Если хранить историю изменений с жестким набором столбцов для каждой
исходной таблицы, структура аудита будет зависеть от структуры этих
таблиц. При добавлении или изменении полей придется менять и аудит.

### Решение

``` sql
CREATE TABLE audit (
    audit_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    table_name TEXT NOT NULL,
    row_id TEXT NOT NULL,
    operation CHAR(1) NOT NULL
        CHECK (operation IN ('I', 'U', 'D')),
    old_data JSONB,
    new_data JSONB,
    changed_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    changed_by TEXT
);

-- Пример записи об изменении строки.
INSERT INTO audit (
    table_name, row_id, operation, old_data, new_data, changed_by
)
VALUES (
    'employees',
    '15',
    'U',
    '{"employee_id": 15, "name": "Иван"}'::jsonb,
    '{"employee_id": 15, "name": "Иванов"}'::jsonb,
    'admin'
);

SELECT *
FROM audit
WHERE table_name = 'employees'
ORDER BY changed_at DESC;
```

### Обоснование

`JSONB` позволяет хранить старое и новое состояние строки без создания
отдельного набора столбцов для каждой исходной таблицы. Для вставки
(`I`) старое состояние обычно отсутствует, для удаления (`D`) --- новое.
Само создание таблицы не начинает автоматически записывать изменения:
для полноценного аудита необходимо дополнительно настроить триггеры или
выполнять запись из контролируемого слоя приложения. Для критически
важного аудита нужно отдельно продумать защиту записей от изменения и
удаления.

------------------------------------------------------------------------

## Вариант 23. Описание структуры в DBML (Schema-as-Code)

### Проблема и недостатки

Скриншоты схемы в Word быстро устаревают и не позволяют надежно
проверить связи, типы полей и ограничения. Текстовое описание можно
хранить вместе с кодом проекта и изменять через систему контроля версий.

### Решение

Ниже приведен пример DBML для трех связанных таблиц: пользователей,
заказов и позиций заказа.

``` dbml
Table users {
  user_id int [pk, increment]
  full_name varchar(120) [not null]
  email varchar(255) [not null, unique]
}

Table orders {
  order_id int [pk, increment]
  user_id int [not null]
  created_at timestamp [not null]
  status varchar(20) [not null]
}

Table order_items {
  item_id int [pk, increment]
  order_id int [not null]
  product_name varchar(150) [not null]
  price numeric(12, 2) [not null]
  qty int [not null]
}

Ref: orders.user_id > users.user_id
Ref: order_items.order_id > orders.order_id
```

### Обоснование

DBML --- текстовый формат описания таблиц и связей. Его можно хранить в
репозитории, просматривать изменения в Git и использовать для генерации
ER-диаграмм или SQL средствами совместимых инструментов. DBML является
форматом описания схемы, а не самостоятельной командой PostgreSQL:
приведенный блок не выполняется напрямую в SQL-консоли. При
необходимости DDL PostgreSQL генерируется или пишется отдельно.

------------------------------------------------------------------------

## Вариант 24. Секционирование таблицы датчиков по месяцам

### Проблема и недостатки

Таблица на сотни миллионов строк становится сложнее в обслуживании.
Удаление старых данных обычным `DELETE` может быть затратным и создавать
большой объем WAL.

### Решение

``` sql
CREATE TABLE sensors (
    sensor_id BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL,
    value NUMERIC(12, 4) NOT NULL,
    PRIMARY KEY (sensor_id, created_at)
) PARTITION BY RANGE (created_at);

-- Секция за декабрь 2026 года.
CREATE TABLE sensors_2026_12
    PARTITION OF sensors
    FOR VALUES FROM ('2026-12-01 00:00:00+00')
                 TO ('2027-01-01 00:00:00+00');

-- Секция за январь 2027 года.
CREATE TABLE sensors_2027_01
    PARTITION OF sensors
    FOR VALUES FROM ('2027-01-01 00:00:00+00')
                 TO ('2027-02-01 00:00:00+00');

-- Запрос к родительской таблице.
SELECT *
FROM sensors
WHERE created_at >= TIMESTAMPTZ '2027-01-01 00:00:00+00'
  AND created_at <  TIMESTAMPTZ '2027-02-01 00:00:00+00';
```

### Обоснование

`PARTITION BY RANGE (created_at)` разделяет данные на физические секции
по диапазонам времени. PostgreSQL может исключать ненужные секции при
запросах с фильтром по `created_at` (partition pruning). Старую секцию
можно удалить целиком командой `DROP TABLE` или `DETACH PARTITION`, что
обычно значительно эффективнее массового удаления строк.

**Важно:** в примере показаны только две месячные секции. Для остальных
месяцев их нужно создавать заранее. Первичный ключ секционированной
таблицы должен включать ключ секционирования, поэтому здесь он
составной: `(sensor_id, created_at)`.

------------------------------------------------------------------------

## Вариант 25. BOOLEAN вместо строковых флагов

### Проблема и недостатки

Значения `'yes'` и `'no'` в `VARCHAR(3)` занимают больше места,
допускают другие строки и требуют текстовых сравнений. Для признака с
двумя состояниями предназначен логический тип.

### Решение

``` sql
CREATE TABLE users (
    user_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_name TEXT NOT NULL,
    is_verified BOOLEAN NOT NULL DEFAULT FALSE,
    is_banned BOOLEAN NOT NULL DEFAULT FALSE,
    is_vip BOOLEAN NOT NULL DEFAULT FALSE
);

INSERT INTO users (user_name, is_verified)
VALUES ('user01', TRUE);

SELECT *
FROM users
WHERE is_verified = TRUE;
```

### Обоснование

`BOOLEAN` хранит логическое значение `TRUE` или `FALSE` (а также
допускает `NULL`, если не задано `NOT NULL`). В PostgreSQL значение
`BOOLEAN` занимает 1 байт. Точный объем экономии относительно
`VARCHAR(3)` зависит от заголовков строк, выравнивания и общего состава
таблицы, поэтому нельзя корректно назвать универсальную экономию для
всей записи. Основное преимущество --- правильная семантика типа и
невозможность записать произвольную строку при `BOOLEAN NOT NULL`.

------------------------------------------------------------------------

## Вариант 26. Домен для процента скидки

### Проблема и недостатки

Поле `INT` без ограничений принимает отрицательные значения и значения
больше 100. Например, скидка `150` не имеет смысла в заданной модели.

### Решение

``` sql
CREATE DOMAIN percent_type AS SMALLINT
    CHECK (VALUE BETWEEN 0 AND 100);

CREATE TABLE discounts (
    discount_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    discount_name TEXT NOT NULL,
    percent percent_type NOT NULL
);

INSERT INTO discounts (discount_name, percent)
VALUES ('Летняя скидка', 15);

-- Значение 150 будет отклонено доменом.
-- INSERT INTO discounts (discount_name, percent)
-- VALUES ('Ошибочная скидка', 150);
```

### Обоснование

`SMALLINT` подходит для целого процента от 0 до 100. Домен объединяет
тип и правило проверки, поэтому его можно использовать в разных
таблицах. Некорректные значения будут отклоняться самой СУБД независимо
от приложения.

------------------------------------------------------------------------

## Вариант 27. Ограничение размера файла

### Проблема и недостатки

Без проверки можно сохранить нулевой, отрицательный или слишком большой
размер файла. Для размера в байтах нужен целочисленный тип с подходящим
диапазоном.

### Решение

``` sql
CREATE TABLE files (
    file_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    file_name TEXT NOT NULL,
    size_bytes INTEGER NOT NULL
        CHECK (size_bytes BETWEEN 1 AND 100000000),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### Обоснование

`INTEGER` хранит значения до 2 147 483 647, чего достаточно для
ограничения в 100 000 000 байт. Сам идентификатор задан как `BIGINT`,
чтобы не ограничивать количество записей небольшим целочисленным
диапазоном. В этом решении под 100 MB понимается 100 000 000 байт. Если
по требованиям имеется в виду 100 MiB, верхняя граница должна быть
`104857600`.

------------------------------------------------------------------------

## Вариант 28. INTERVAL для длительности урока

### Проблема и недостатки

Строка вроде `1 час 30 минут` неудобна для арифметики и может иметь
разные варианты написания. Для временной длительности в PostgreSQL есть
тип `INTERVAL`.

### Решение

``` sql
CREATE TABLE schedule (
    lesson_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    lesson_name TEXT NOT NULL,
    starts_at TIMESTAMP NOT NULL,
    duration INTERVAL NOT NULL
        CHECK (duration > INTERVAL '0')
);

INSERT INTO schedule (lesson_name, starts_at, duration)
VALUES (
    'Математика',
    TIMESTAMP '2026-12-17 09:00:00',
    INTERVAL '1 hour 30 minutes'
);

-- Рассчитать время окончания урока.
SELECT lesson_name,
       starts_at,
       duration,
       starts_at + duration AS ends_at
FROM schedule;
```

### Обоснование

`INTERVAL` предназначен для хранения длительности и поддерживает
арифметику с датами и временем. Ограничение запрещает нулевую и
отрицательную длительность. Если по правилам системы допустимы только
часы и минуты, а календарные месяцы и дни не нужны, это требование
следует дополнительно закрепить в логике приложения или отдельном
ограничении.

------------------------------------------------------------------------

## Вариант 29. Несколько адресов клиента: отдельная таблица или JSONB

### Проблема и недостатки

Поля `addr1` и `addr2` задают искусственное ограничение на два адреса.
При появлении третьего адреса придется менять структуру таблицы, а
запросы по адресам станут неудобными.

### Решение A --- отдельная таблица (рекомендуется для OLTP)

``` sql
CREATE TABLE customers (
    customer_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name TEXT NOT NULL
);

CREATE TABLE customer_addresses (
    address_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id INT NOT NULL
        REFERENCES customers (customer_id) ON DELETE CASCADE,
    address_type TEXT NOT NULL,
    city TEXT NOT NULL,
    street TEXT NOT NULL,
    house TEXT NOT NULL,
    postal_code TEXT
);

CREATE INDEX idx_customer_addresses_customer
    ON customer_addresses (customer_id);

INSERT INTO customers (full_name)
VALUES ('Иван Петров')
RETURNING customer_id;

-- Пример добавления адреса для клиента с customer_id = 1.
INSERT INTO customer_addresses (
    customer_id, address_type, city, street, house, postal_code
)
VALUES (1, 'home', 'Москва', 'Лесная', '10', '125000');

SELECT c.full_name, a.address_type, a.city, a.street, a.house
FROM customers AS c
JOIN customer_addresses AS a
    ON a.customer_id = c.customer_id
WHERE c.customer_id = 1;
```

### Решение B --- JSONB

``` sql
CREATE TABLE customers_with_json (
    customer_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name TEXT NOT NULL,
    addresses JSONB NOT NULL DEFAULT '[]'::jsonb,
    CHECK (jsonb_typeof(addresses) = 'array')
);

INSERT INTO customers_with_json (full_name, addresses)
VALUES (
    'Иван Петров',
    '[
       {"type": "home", "city": "Москва", "street": "Лесная", "house": "10"},
       {"type": "work", "city": "Москва", "street": "Тверская", "house": "5"}
     ]'::jsonb
);
```

### Сравнение и выбор

-   **Отдельная таблица** лучше подходит для OLTP: адреса можно
    независимо добавлять, изменять и удалять; легко создавать внешние
    ключи, уникальные ограничения и индексы по отдельным полям.
-   **JSONB** удобен, если структура адресов часто меняется, данные
    обычно читаются и обновляются целиком, а поиск по отдельным
    атрибутам не является основным сценарием.
-   Для обычной системы учета клиентов предпочтительна отдельная
    таблица: она обеспечивает нормализацию и более строгую целостность
    данных.

------------------------------------------------------------------------

## Вариант 30. CHAR(n), VARCHAR(n) и TEXT для ФИО

### Проблема и недостатки

`CHAR(100)` имеет фиксированную длину и дополняет короткие значения
пробелами. Для ФИО длина заранее неизвестна и обычно не должна быть
фиксированной.

### Решение

``` sql
CREATE TABLE people (
    person_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name TEXT NOT NULL
        CHECK (BTRIM(full_name) <> '')
);

INSERT INTO people (full_name)
VALUES ('Иванов Иван Иванович');
```

### Обоснование

-   `CHAR(n)` (`character(n)`) --- строка фиксированной длины. Короткие
    значения дополняются пробелами до указанной длины. Для ФИО это
    обычно неудобно.
-   `VARCHAR(n)` (`character varying(n)`) --- строка переменной длины с
    ограничением максимального количества символов.
-   `TEXT` --- строка переменной длины без явно заданного лимита в
    объявлении столбца.

В PostgreSQL `TEXT` и `VARCHAR` обычно имеют одинаковые характеристики
хранения и производительности; `VARCHAR(n)` нужен, когда ограничение
длины является частью требований. Для ФИО разумно использовать `TEXT`
либо `VARCHAR` с обоснованным лимитом. В примере выбран `TEXT`, а
`CHECK` запрещает пустую строку и строку, состоящую только из пробелов.

------------------------------------------------------------------------

## Общий вывод

В работе рассмотрены способы описания структуры данных и правил
целостности непосредственно средствами PostgreSQL. Выбор
специализированных типов и декларативных ограничений помогает:

1.  Проверять корректность данных на уровне СУБД, а не только в
    приложении.
2.  Уменьшать дублирование правил между таблицами.
3.  Использовать индексы и специализированные операторы для ускорения
    поиска.
4.  Надежно описывать диапазоны дат и времени, идентификаторы, денежные
    значения и бинарные данные.
5.  Разделять объекты и права доступа по схемам.
6.  Упрощать сопровождение структуры базы данных.

Главный принцип: тип столбца должен соответствовать смыслу хранимых
данных, а ограничения целостности следует по возможности задавать
декларативно в самой базе данных. Специализированные конструкции нужно
применять по назначению: например, `ENUM` --- для небольшого стабильного
набора значений, справочник --- для расширяемых данных, `JSONB` --- для
гибких документов, а отдельные связанные таблицы --- для нормализованных
OLTP-данных.
