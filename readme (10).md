# Практическая работа №6

## Вариант 10 --- «Каршеринг»

**Тема:** методы организации и обеспечения целостности данных в
реляционных СУБД.\
**СУБД:** PostgreSQL.\
**Язык процедурной части:** PL/pgSQL.

## 1. Цель работы

Создать базу данных каршеринга и реализовать декларативные ограничения
целостности с помощью `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`,
`NOT NULL`, `DEFAULT`, `CHECK`, а также процедурную проверку с помощью
триггера.

## 2. Предметная область и бизнес-правила

В системе учитываются водители, автомобили и аренды.

Для варианта 10 заданы следующие правила:

1.  Стаж водителя должен составлять не менее двух лет.
2.  Конечный пробег аренды не может быть меньше начального.
3.  Начать аренду можно только тогда, когда автомобиль имеет статус
    `available`.

Для реализации достаточно трех таблиц:

-   `drivers` --- сведения о водителях;
-   `cars` --- сведения об автомобилях и их текущем статусе;
-   `rentals` --- сведения об арендах.

## 3. Декларативная целостность

Создадим отдельную схему, чтобы объекты работы не смешивались с другими
таблицами базы данных.

``` sql
CREATE SCHEMA IF NOT EXISTS carsharing_integrity;
SET search_path TO carsharing_integrity, public;

-- 1. Водители
CREATE TABLE drivers (
    driver_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20) NOT NULL UNIQUE,
    experience_years INT NOT NULL
        CHECK (experience_years >= 2)
);

-- 2. Автомобили
CREATE TABLE cars (
    car_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    plate_number VARCHAR(15) NOT NULL UNIQUE,
    brand VARCHAR(50) NOT NULL,
    model VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'available'
        CHECK (status IN ('available', 'rented', 'maintenance'))
);

-- 3. Аренды
CREATE TABLE rentals (
    rental_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    driver_id INT NOT NULL
        REFERENCES drivers(driver_id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,

    car_id INT NOT NULL
        REFERENCES cars(car_id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,

    started_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    ended_at TIMESTAMPTZ,

    start_mileage INT NOT NULL CHECK (start_mileage >= 0),
    end_mileage INT,

    status VARCHAR(20) NOT NULL DEFAULT 'planned'
        CHECK (status IN ('planned', 'active', 'completed', 'cancelled')),

    CONSTRAINT chk_rental_dates
        CHECK (ended_at IS NULL OR ended_at >= started_at),

    CONSTRAINT chk_rental_mileage
        CHECK (end_mileage IS NULL OR end_mileage >= start_mileage)
);
```

### Обоснование ограничений

**Целостность сущностей:**

-   `driver_id`, `car_id` и `rental_id` --- первичные ключи. Они
    однозначно определяют каждую запись.
-   `phone` и `plate_number` имеют ограничение `UNIQUE`, поэтому один
    номер телефона или государственный номер автомобиля нельзя указать
    повторно.

**Доменная целостность:**

-   `NOT NULL` запрещает оставлять обязательные поля пустыми.
-   `DEFAULT 'available'` задает новый автомобиль как доступный, если
    статус не указан.
-   `DEFAULT CURRENT_TIMESTAMP` автоматически записывает время создания
    аренды.
-   `CHECK (experience_years >= 2)` проверяет минимальный стаж водителя.
-   `CHECK (end_mileage IS NULL OR end_mileage >= start_mileage)`
    запрещает указывать конечный пробег меньше начального.
-   Проверки `CHECK` также ограничивают допустимые статусы автомобиля и
    аренды и запрещают отрицательный пробег.

**Ссылочная целостность:**

-   `rentals.driver_id` ссылается на водителя, а `rentals.car_id` --- на
    автомобиль.
-   `ON DELETE RESTRICT` не позволяет удалить водителя или автомобиль,
    если на них ссылается запись аренды. Это сохраняет историю аренд.
-   `ON UPDATE CASCADE` автоматически обновляет внешние ключи в арендах,
    если идентификатор связанного водителя или автомобиля изменен.

## 4. Процедурная целостность --- триггер

Обычное ограничение `CHECK` проверяет значения одной строки и не может
надежно проверить текущий статус автомобиля в другой таблице. Поэтому
это правило реализуется триггером.

При переводе аренды в статус `active` функция:

1.  Находит автомобиль и блокирует его строку с помощью `FOR UPDATE`.
2.  Проверяет, что статус автомобиля равен `available`.
3.  Если автомобиль доступен, меняет его статус на `rented`.
4.  Если автомобиль занят или находится на обслуживании, прерывает
    операцию с понятной ошибкой.

Блокировка строки нужна, чтобы две параллельные операции не начали
аренду одного автомобиля одновременно.

``` sql
CREATE OR REPLACE FUNCTION fn_check_car_before_rental_start()
RETURNS TRIGGER
AS $$
DECLARE
    v_car_status VARCHAR(20);
    v_starting_rental BOOLEAN;
BEGIN
    -- Проверяем только момент начала аренды:
    -- INSERT сразу с active или переход в active при UPDATE.
    v_starting_rental :=
        NEW.status = 'active'
        AND (
            TG_OP = 'INSERT'
            OR OLD.status IS DISTINCT FROM 'active'
        );

    IF v_starting_rental THEN
        -- Блокируем строку автомобиля на время транзакции.
        SELECT status
        INTO v_car_status
        FROM cars
        WHERE car_id = NEW.car_id
        FOR UPDATE;

        IF NOT FOUND THEN
            RAISE EXCEPTION 'Автомобиль с ID % не найден', NEW.car_id;
        END IF;

        IF v_car_status <> 'available' THEN
            RAISE EXCEPTION
                'Нельзя начать аренду: автомобиль ID % имеет статус "%", требуется "available"',
                NEW.car_id, v_car_status;
        END IF;

        -- После успешной проверки автомобиль становится занятым.
        UPDATE cars
        SET status = 'rented'
        WHERE car_id = NEW.car_id;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_check_car_before_rental_start
BEFORE INSERT OR UPDATE OF status, car_id
ON rentals
FOR EACH ROW
EXECUTE FUNCTION fn_check_car_before_rental_start();
```

**Почему триггер срабатывает не при каждом обновлении?**\
Проверка выполняется только при создании активной аренды или при
переходе существующей аренды в статус `active`. Например, изменение даты
уже активной аренды не должно повторно проверять доступность автомобиля.

> В рамках этой работы реализуется именно правило начала аренды. Возврат
> автомобиля в статус `available` после завершения аренды можно оформить
> отдельным триггером, но это не требуется в условии варианта 10.

## 5. Тестирование

Тесты ниже рассчитаны на выполнение после создания таблиц и триггера.
Сначала добавим исходные данные.

``` sql
SET search_path TO carsharing_integrity, public;

INSERT INTO drivers (full_name, phone, experience_years)
VALUES
    ('Иван Петров', '+79990000001', 5),
    ('Анна Смирнова', '+79990000002', 3);

INSERT INTO cars (plate_number, brand, model, status)
VALUES
    ('А123АА', 'Kia', 'Rio', 'available'),
    ('В456ВВ', 'Hyundai', 'Solaris', 'maintenance');
```

### Тест 1. Успешное начало аренды

Автомобиль с ID `1` имеет статус `available`. Начинаем аренду.

``` sql
INSERT INTO rentals (
    driver_id,
    car_id,
    start_mileage,
    status
)
VALUES (1, 1, 15000, 'active');

SELECT car_id, status
FROM cars
WHERE car_id = 1;
```

**Ожидаемый результат:**

-   запись об аренде успешно добавляется;
-   статус автомобиля с ID `1` автоматически меняется с `available` на
    `rented`.

### Тест 2. Попытка начать аренду недоступного автомобиля

Автомобиль с ID `2` имеет статус `maintenance`. Попытка начать его
аренду должна завершиться ошибкой.

``` sql
INSERT INTO rentals (
    driver_id,
    car_id,
    start_mileage,
    status
)
VALUES (2, 2, 23000, 'active');
```

**Ожидаемый результат:** PostgreSQL выдаст исключение:

``` text
Нельзя начать аренду: автомобиль ID 2 имеет статус "maintenance",
требуется "available"
```

Запись в `rentals` не будет добавлена.

### Тест 3. Нарушение ограничения по стажу

``` sql
INSERT INTO drivers (full_name, phone, experience_years)
VALUES ('Петр Иванов', '+79990000003', 1);
```

**Ожидаемый результат:** PostgreSQL отклонит запись из-за ограничения
`CHECK (experience_years >= 2)`.

### Тест 4. Нарушение ограничения по пробегу

``` sql
INSERT INTO rentals (
    driver_id,
    car_id,
    start_mileage,
    end_mileage,
    status
)
VALUES (2, 1, 30000, 29000, 'planned');
```

**Ожидаемый результат:** PostgreSQL отклонит запись из-за ограничения
`chk_rental_mileage`, так как конечный пробег меньше начального.

### Тест 5. Нарушение ссылочной целостности

``` sql
DELETE FROM cars
WHERE car_id = 1;
```

**Ожидаемый результат:** PostgreSQL запретит удаление автомобиля,
поскольку на него уже ссылается запись в `rentals`
(`ON DELETE RESTRICT`).

**Важно:** каждый тест, который должен завершиться ошибкой, запускайте
отдельно. В PostgreSQL ошибка внутри транзакции переводит ее в состояние
aborted до выполнения `ROLLBACK`. Для повторного запуска такого теста
выполните `ROLLBACK` или начните новую транзакцию.

## 6. Проверка результата

После успешного теста можно просмотреть данные:

``` sql
SELECT
    r.rental_id,
    d.full_name AS driver,
    c.plate_number,
    c.brand,
    c.model,
    r.started_at,
    r.start_mileage,
    r.status AS rental_status,
    c.status AS car_status
FROM rentals AS r
JOIN drivers AS d ON d.driver_id = r.driver_id
JOIN cars AS c ON c.car_id = r.car_id
ORDER BY r.rental_id;
```

Запрос соединяет три таблицы и показывает аренду вместе с данными
водителя и автомобиля.

## 7. Вывод

В ходе практической работы разработана простая структура базы данных
каршеринга из трех таблиц: водители, автомобили и аренды.

Декларативные ограничения обеспечивают:

-   уникальность идентификаторов, телефонов и государственных номеров;
-   обязательное заполнение необходимых полей;
-   минимальный стаж водителя не менее двух лет;
-   корректность пробега и допустимых статусов;
-   сохранение ссылок на водителей и автомобили.

Триггер обеспечивает бизнес-правило варианта 10: аренда может перейти в
активное состояние только при доступном статусе автомобиля. После
успешной проверки автомобиль автоматически помечается как занятый. Таким
образом, в работе использованы как декларативные, так и процедурные
механизмы обеспечения целостности данных.

## 8. Контрольные вопросы

В предоставленном документе после эталонного примера раздел с
формулировками контрольных вопросов отсутствует. Поэтому ответы на
конкретные вопросы добавить невозможно без их текста.
