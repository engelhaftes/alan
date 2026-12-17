# Практическая работа №7
## Вариант №10 — «Аптечная сеть»

### 1. Цель работы

Освоить основные команды языка определения данных SQL (DDL) в PostgreSQL: `CREATE`, `ALTER`, `COMMENT`, `TRUNCATE` и `DROP`. В рамках варианта №10 необходимо создать структуру базы данных аптечной сети, состоящую из трёх взаимосвязанных таблиц, изменить её согласно заданию, добавить комментарии и выполнить очистку временной таблицы.

### 2. Предметная область и структура базы данных

Для предметной области «Аптечная сеть» используются три таблицы:

- `manufacturers` — производители лекарственных препаратов;
- `drugs` — лекарственные препараты;
- `batches` — партии препаратов с датами производства и окончания срока годности.

Связи между таблицами:

- один производитель может выпускать несколько препаратов;
- один препарат может иметь несколько партий;
- каждая партия относится к одному препарату.

Схема связей:

```text
manufacturers (1) ───── (М) drugs (1) ───── (М) batches
```

### 3. Создание схемы и таблиц (`CREATE`)

Сначала создаётся отдельная схема `pharmacy_network`. Команда `SET search_path` указывает PostgreSQL, в какой схеме создавать последующие объекты.

```sql
-- Создание отдельной схемы аптечной сети
CREATE SCHEMA IF NOT EXISTS pharmacy_network;

-- Выбор созданной схемы для дальнейшей работы
SET search_path TO pharmacy_network, public;

-- Таблица производителей
CREATE TABLE manufacturers (
    manufacturer_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    manufacturer_name VARCHAR(120) NOT NULL UNIQUE,
    country VARCHAR(80) NOT NULL,
    phone VARCHAR(20)
);

-- Таблица лекарственных препаратов
CREATE TABLE drugs (
    drug_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    drug_name VARCHAR(120) NOT NULL,
    dosage VARCHAR(50) NOT NULL,
    manufacturer_id INT NOT NULL,
    old_barcode VARCHAR(30),

    CONSTRAINT fk_drugs_manufacturer
        FOREIGN KEY (manufacturer_id)
        REFERENCES manufacturers(manufacturer_id)
        ON DELETE RESTRICT,

    CONSTRAINT uq_drug_manufacturer_dosage
        UNIQUE (drug_name, manufacturer_id, dosage)
);

-- Таблица партий лекарственных препаратов
CREATE TABLE batches (
    batch_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    drug_id INT NOT NULL,
    batch_number VARCHAR(40) NOT NULL UNIQUE,
    mfg_date DATE NOT NULL,
    expiry_date DATE NOT NULL,
    quantity INT NOT NULL DEFAULT 0 CHECK (quantity >= 0),

    CONSTRAINT fk_batches_drug
        FOREIGN KEY (drug_id)
        REFERENCES drugs(drug_id)
        ON DELETE RESTRICT
);
```

**Пояснение:**

- `PRIMARY KEY` задаёт первичный ключ каждой таблицы.
- `GENERATED ALWAYS AS IDENTITY` автоматически создаёт значения идентификаторов.
- `FOREIGN KEY` связывает таблицы между собой.
- `NOT NULL` запрещает оставлять обязательное поле пустым.
- `UNIQUE` запрещает повторение значений.
- `DEFAULT 0` задаёт количество по умолчанию.
- `CHECK (quantity >= 0)` запрещает указывать отрицательное количество.
- `ON DELETE RESTRICT` не позволяет удалить производителя или препарат, если на него ссылаются записи в связанных таблицах.

### 4. Изменение структуры таблиц (`ALTER TABLE`)

В соответствии с вариантом №10 необходимо добавить признак рецептурного препарата, установить проверку дат производства и окончания срока годности, а также удалить устаревший штрихкод.

```sql
-- 1. Добавление признака рецептурного препарата
-- По умолчанию препарат не является рецептурным
ALTER TABLE drugs
    ADD COLUMN is_prescription BOOLEAN DEFAULT FALSE;

-- 2. Добавление именованного ограничения:
-- срок годности должен быть позже даты производства
ALTER TABLE batches
    ADD CONSTRAINT chk_batch_expiry_date
    CHECK (expiry_date > mfg_date);

-- 3. Удаление устаревшего столбца старого штрихкода
ALTER TABLE drugs
    DROP COLUMN old_barcode;
```

**Пояснение:**

1. `ADD COLUMN` добавляет новый столбец `is_prescription` с логическим типом `BOOLEAN`. Если значение не указано, автоматически устанавливается `FALSE`.
2. `ADD CONSTRAINT` добавляет именованное ограничение `chk_batch_expiry_date`. Оно проверяет, что дата окончания срока годности позже даты производства.
3. `DROP COLUMN` удаляет ненужный столбец `old_barcode` из таблицы `drugs`.

### 5. Документирование таблиц и столбцов (`COMMENT`)

Команда `COMMENT ON` добавляет пояснения к объектам базы данных. Эти комментарии сохраняются в системном каталоге PostgreSQL.

```sql
-- Комментарии к таблицам
COMMENT ON TABLE manufacturers IS
    'Справочник производителей лекарственных препаратов';

COMMENT ON TABLE drugs IS
    'Список лекарственных препаратов аптечной сети';

COMMENT ON TABLE batches IS
    'Информация о партиях препаратов, датах производства и сроках годности';

-- Комментарии к ключевым столбцам
COMMENT ON COLUMN manufacturers.manufacturer_id IS
    'Уникальный идентификатор производителя';

COMMENT ON COLUMN drugs.drug_id IS
    'Уникальный идентификатор лекарственного препарата';

COMMENT ON COLUMN drugs.is_prescription IS
    'Признак того, что для приобретения препарата требуется рецепт';

COMMENT ON COLUMN batches.batch_id IS
    'Уникальный идентификатор партии препарата';

COMMENT ON COLUMN batches.expiry_date IS
    'Дата окончания срока годности партии';
```

### 6. Проверка работы и очистка временной таблицы (`TRUNCATE`, `DROP`)

Для проверки создадим несколько тестовых записей в основных таблицах. Затем создадим временную таблицу журнала импорта, добавим в неё две записи, очистим её и удалим.

```sql
-- Добавление тестовых производителей
INSERT INTO manufacturers (manufacturer_name, country, phone)
VALUES
    ('ФармаПро', 'Россия', '+7-900-111-22-33'),
    ('МедЛайн', 'Беларусь', '+375-29-111-22-33');

-- Добавление тестовых препаратов
INSERT INTO drugs (drug_name, dosage, manufacturer_id, is_prescription)
VALUES
    (
        'Парацетамол',
        '500 мг',
        (SELECT manufacturer_id
         FROM manufacturers
         WHERE manufacturer_name = 'ФармаПро'),
        FALSE
    ),
    (
        'Амоксициллин',
        '250 мг',
        (SELECT manufacturer_id
         FROM manufacturers
         WHERE manufacturer_name = 'МедЛайн'),
        TRUE
    );

-- Добавление тестовых партий
INSERT INTO batches (drug_id, batch_number, mfg_date, expiry_date, quantity)
VALUES
    (
        (SELECT drug_id
         FROM drugs
         WHERE drug_name = 'Парацетамол'
           AND dosage = '500 мг'),
        'PAR-2026-001',
        DATE '2026-01-10',
        DATE '2028-01-10',
        100
    ),
    (
        (SELECT drug_id
         FROM drugs
         WHERE drug_name = 'Амоксициллин'
           AND dosage = '250 мг'),
        'AMX-2026-001',
        DATE '2026-02-15',
        DATE '2027-02-15',
        50
    );

-- Проверка созданных записей
SELECT
    m.manufacturer_name,
    d.drug_name,
    d.dosage,
    d.is_prescription,
    b.batch_number,
    b.mfg_date,
    b.expiry_date,
    b.quantity
FROM manufacturers AS m
JOIN drugs AS d
    ON d.manufacturer_id = m.manufacturer_id
JOIN batches AS b
    ON b.drug_id = d.drug_id
ORDER BY d.drug_name;

-- Создание временной таблицы журнала импорта
CREATE TABLE temp_import_log (
    log_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    imported_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    message TEXT NOT NULL
);

-- Добавление двух тестовых записей в журнал
INSERT INTO temp_import_log (message)
VALUES
    ('Импортированы данные о производителях'),
    ('Импортированы данные о лекарственных препаратах');

-- Просмотр записей журнала перед очисткой
SELECT * FROM temp_import_log;

-- Очистка таблицы со сбросом счётчика идентификаторов
TRUNCATE TABLE temp_import_log RESTART IDENTITY CASCADE;

-- Безопасное удаление временной таблицы
DROP TABLE IF EXISTS temp_import_log;
```

**Пояснение:**

- `INSERT INTO` добавляет записи в таблицы.
- `SELECT` позволяет проверить содержимое созданных таблиц.
- `JOIN` объединяет данные производителей, препаратов и партий по внешним ключам.
- `TRUNCATE TABLE` быстро удаляет все строки таблицы.
- `RESTART IDENTITY` сбрасывает счётчики столбцов идентификаторов, связанных с очищаемой таблицей.
- `CASCADE` позволяет выполнить очистку с учётом зависимых таблиц и внешних ключей.
- `DROP TABLE IF EXISTS` удаляет временную таблицу, если она существует. Если таблицы уже нет, команда не вызывает ошибку.

В этом примере `temp_import_log` не имеет зависимых таблиц, но `CASCADE` указан в команде `TRUNCATE` в соответствии с требованиями задания.

### 7. Проверка результата

После выполнения скрипта можно проверить созданные таблицы и их структуру следующими командами в `psql`:

```sql
-- Просмотр таблиц текущей схемы
\dt pharmacy_network.*

-- Просмотр структуры таблицы производителей
\d+ pharmacy_network.manufacturers

-- Просмотр структуры таблицы препаратов
\d+ pharmacy_network.drugs

-- Просмотр структуры таблицы партий
\d+ pharmacy_network.batches
```

Также можно проверить данные и ограничения обычными SQL-запросами:

```sql
-- Проверка препаратов и признака рецептурности
SELECT drug_name, dosage, is_prescription
FROM pharmacy_network.drugs;

-- Проверка дат производства и окончания срока годности
SELECT batch_number, mfg_date, expiry_date
FROM pharmacy_network.batches;

-- Проверка комментариев к таблицам
SELECT
    c.relname AS table_name,
    obj_description(c.oid, 'pg_class') AS table_comment
FROM pg_class AS c
JOIN pg_namespace AS n
    ON n.oid = c.relnamespace
WHERE n.nspname = 'pharmacy_network'
  AND c.relkind = 'r';
```

Ожидаемый результат:

- созданы схема `pharmacy_network` и три основные таблицы;
- таблицы связаны первичными и внешними ключами;
- в `drugs` присутствует столбец `is_prescription` со значением по умолчанию `FALSE`;
- в `batches` действует ограничение `chk_batch_expiry_date`;
- столбец `old_barcode` отсутствует;
- к таблицам и ключевым полям добавлены комментарии;
- тестовые записи добавлены в основные таблицы;
- временная таблица очищена и удалена.

**Важно:** основной скрипт рассчитан на первое выполнение в новой или пустой схеме `pharmacy_network`. При повторном запуске создания таблиц PostgreSQL сообщит, что таблицы уже существуют. Не следует удалять всю схему ради повторного запуска, если в ней есть нужные данные.

### 8. Ответы на контрольные вопросы

**1. Какие команды относятся к подмножеству DDL (Data Definition Language), и чем они отличаются от команд DML?**

DDL — это язык определения данных. Он используется для создания, изменения и удаления объектов базы данных.

Основные команды DDL:

- `CREATE` — создание объектов;
- `ALTER` — изменение структуры объектов;
- `DROP` — удаление объектов;
- `TRUNCATE` — быстрая очистка таблицы;
- `COMMENT` — добавление комментариев к объектам.

DML (Data Manipulation Language) предназначен для работы с данными внутри таблиц. К нему относятся `INSERT`, `UPDATE`, `DELETE` и `SELECT` (в некоторых классификациях `SELECT` выделяют в отдельную группу DQL).

Главное отличие: DDL управляет структурой базы данных, а DML — записями в таблицах.

**2. В чем принципиальная разница между командами `DELETE FROM table`, `TRUNCATE TABLE table` и `DROP TABLE table`?**

- `DELETE FROM table` удаляет строки из таблицы. Можно использовать `WHERE`, чтобы удалить только определённые записи. Сама таблица остаётся.
- `TRUNCATE TABLE table` быстро удаляет все строки таблицы. Структура таблицы сохраняется. При использовании `RESTART IDENTITY` сбрасываются связанные счётчики идентификаторов.
- `DROP TABLE table` удаляет саму таблицу вместе с её структурой, данными и связанными с ней объектами в рамках правил зависимостей.

Таким образом, `DELETE` удаляет выбранные строки, `TRUNCATE` очищает всю таблицу, а `DROP` удаляет таблицу целиком.

**3. Как работает ключевое слово `CASCADE` при выполнении команды `DROP TABLE` или `DROP SCHEMA`, и чем оно опасно в промышленной среде?**

`CASCADE` автоматически удаляет объекты, которые зависят от удаляемого объекта.

Например, при удалении таблицы с `DROP TABLE ... CASCADE` могут быть удалены зависимые представления и другие объекты. При удалении схемы с `DROP SCHEMA ... CASCADE` удаляются сама схема и содержащиеся в ней объекты.

Это опасно в промышленной среде, потому что можно случайно удалить важные объекты и нарушить работу приложения или базы данных. Поэтому перед использованием `CASCADE` необходимо проверить зависимости и убедиться, что удаление действительно требуется.

**4. Что произойдет при выполнении `ALTER TABLE ... ADD COLUMN ... NOT NULL` для таблицы, в которой уже есть строки, если не указать `DEFAULT`?**

Если таблица уже содержит строки, PostgreSQL не сможет заполнить новый обязательный столбец значениями для существующих записей. В результате команда завершится ошибкой, поскольку в новом столбце должны находиться значения, отличные от `NULL`.

Чтобы избежать ошибки, можно добавить столбец с `DEFAULT`, либо сначала добавить его без `NOT NULL`, заполнить существующие строки, а затем установить ограничение `NOT NULL`.

**5. Где в PostgreSQL хранятся метаданные о созданных таблицах, столбцах и комментариях (`COMMENT ON`), и как их посмотреть через `psql` (`\dt`, `\d+`) или `information_schema`?**

Метаданные PostgreSQL хранятся в системном каталоге базы данных. В частности:

- `pg_class` содержит сведения о таблицах и других отношениях;
- `pg_attribute` содержит сведения о столбцах;
- `pg_namespace` содержит сведения о схемах;
- `pg_description` хранит комментарии к объектам базы данных.

Посмотреть таблицы через `psql` можно командой:

```sql
\dt pharmacy_network.*
```

Посмотреть подробную структуру и комментарии таблицы:

```sql
\d+ pharmacy_network.drugs
```

Также для получения информации можно использовать представления `information_schema`, например:

```sql
-- Просмотр столбцов таблиц схемы
SELECT
    table_name,
    column_name,
    data_type,
    is_nullable,
    column_default
FROM information_schema.columns
WHERE table_schema = 'pharmacy_network'
ORDER BY table_name, ordinal_position;

-- Просмотр ограничений таблиц
SELECT
    table_name,
    constraint_name,
    constraint_type
FROM information_schema.table_constraints
WHERE table_schema = 'pharmacy_network'
ORDER BY table_name, constraint_name;
```

`information_schema` предоставляет стандартные представления с информацией о структуре базы данных. Комментарии PostgreSQL можно посмотреть через `\d+` или системный каталог `pg_description`.

### 9. Вывод

В ходе практической работы №7 был разработан вариант №10 на тему «Аптечная сеть».

Создана отдельная схема `pharmacy_network` и три взаимосвязанные таблицы: `manufacturers`, `drugs` и `batches`. Для обеспечения целостности данных использованы первичные и внешние ключи, ограничения `NOT NULL`, `UNIQUE`, `DEFAULT` и `CHECK`.

С помощью `ALTER TABLE` добавлен признак рецептурного препарата, установлено ограничение на даты производства и окончания срока годности, удалён устаревший столбец `old_barcode`. Для документирования объектов использована команда `COMMENT ON`.

В завершение добавлены тестовые данные, создана и очищена временная таблица с помощью `TRUNCATE TABLE RESTART IDENTITY CASCADE`, после чего она удалена командой `DROP TABLE IF EXISTS`.

Таким образом, выполнены основные требования практической работы и рассмотрен жизненный цикл объектов базы данных средствами DDL.
