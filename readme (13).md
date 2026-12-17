# Самостоятельная работа №6
## Решения всех 30 вариантов

> **СУБД:** PostgreSQL 15+  
> **Формат:** диагностика нарушения целостности, SQL-решение и краткое объяснение последствий.
>
> В исходном задании не приведены полные `CREATE TABLE` для всех вариантов. Поэтому используются имена таблиц и полей из условия, а для внешних ключей и триггеров — типовые имена ограничений. Перед запуском нужно сверить имена ограничений, первичных ключей и типы столбцов со своей схемой.
>
> Скрипты рассчитаны на PostgreSQL. Перед выполнением миграций на рабочей базе сделайте резервную копию. Существующие некорректные данные в некоторых вариантах нужно исправить до добавления ограничений.

---

## Вариант 1. Ошибочное каскадное удаление договоров

**Нарушение:** ссылочная и бизнес-целостность. `ON DELETE CASCADE` удаляет договоры вместе с записью менеджера, хотя договоры должны храниться как история.

**Решение:** запретить физическое удаление сотрудника, пока на него ссылаются договоры. При увольнении использовать мягкое удаление.

```sql
ALTER TABLE contracts
    DROP CONSTRAINT fk_contracts_manager;

ALTER TABLE contracts
    ADD CONSTRAINT fk_contracts_manager
    FOREIGN KEY (manager_id)
    REFERENCES employees (emp_id)
    ON DELETE RESTRICT
    ON UPDATE CASCADE;

ALTER TABLE employees
    ADD COLUMN IF NOT EXISTS is_active BOOLEAN NOT NULL DEFAULT TRUE;

-- Увольнение: запись и исторические связи сохраняются.
UPDATE employees
SET is_active = FALSE
WHERE emp_id = 10;
```

**Объяснение:** `RESTRICT` не позволит удалить менеджера, пока существуют связанные договоры. Деактивация сохраняет историю. Побочный эффект — удалить такую запись физически нельзя, пока не изменена или не переназначена связь.

---

## Вариант 2. Несколько `NULL` в уникальном поле паспорта

**Нарушение:** сущностная целостность бизнес-правила уникальности. Обычный `UNIQUE` в PostgreSQL по умолчанию считает значения `NULL` не равными друг другу, поэтому допускает несколько строк с `NULL`.

**Решение для PostgreSQL 15+:**

```sql
ALTER TABLE users
    DROP CONSTRAINT IF EXISTS users_passport_no_key;

ALTER TABLE users
    ADD CONSTRAINT uq_users_passport_no
    UNIQUE NULLS NOT DISTINCT (passport_no);
```

**Объяснение:** `NULLS NOT DISTINCT` заставляет ограничение считать `NULL` одинаковыми значениями. Поэтому допускается не более одной строки с `NULL` и не допускаются повторяющиеся номера паспортов. Перед добавлением ограничения нужно устранить уже существующие повторения, включая лишние `NULL`; иначе команда завершится ошибкой.

---

## Вариант 3. Гонка при списании денег со счёта

**Нарушение:** транзакционная целостность. Две транзакции одновременно читают один баланс и принимают решение на основании устаревшего значения. Это вариант гонки данных (Lost Update).

**Решение:** проверка на уровне таблицы и блокировка строки при списании.

```sql
ALTER TABLE accounts
    ADD CONSTRAINT chk_accounts_balance_nonnegative
    CHECK (balance >= 0);

BEGIN;

SELECT balance
FROM accounts
WHERE account_id = 1
FOR UPDATE;

-- Приложение проверяет, что полученный баланс не меньше 1000.
UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 1
  AND balance >= 1000;

-- Приложение должно проверить, что UPDATE изменил ровно одну строку.
COMMIT;
```

**Более короткий и безопасный вариант списания:** условное обновление само выполняет проверку и изменение атомарно.

```sql
UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 1
  AND balance >= 1000;
```

Если обновлено 0 строк, средств недостаточно либо счёт не найден.

**Объяснение:** `FOR UPDATE` блокирует строку счёта до завершения транзакции, поэтому второе списание дождётся первого. `CHECK` служит дополнительной защитой от отрицательного баланса. Возможны ожидание блокировок и взаимные блокировки; транзакции следует делать короткими.

---

## Вариант 4. Дата доставки раньше даты создания

**Нарушение:** доменная целостность — нарушено правило последовательности дат.

**Решение:** добавить табличное ограничение. `NOT VALID` позволяет сначала установить правило, не проверяя старые строки, а затем проверить их отдельно.

```sql
ALTER TABLE orders
    ADD CONSTRAINT chk_orders_delivery_date
    CHECK (
        delivered_at IS NULL
        OR delivered_at >= created_at
    ) NOT VALID;

-- Найти старые строки, которые не проходят проверку.
SELECT *
FROM orders
WHERE delivered_at IS NOT NULL
  AND delivered_at < created_at;

-- После исправления найденных данных:
ALTER TABLE orders
    VALIDATE CONSTRAINT chk_orders_delivery_date;
```

**Объяснение:** новые и изменяемые строки сразу проверяются ограничением. `VALIDATE CONSTRAINT` проверяет уже сохранённые данные. Условие `IS NULL` допускает ещё не доставленные заказы. Проверка может потребовать чтения таблицы и создать нагрузку.

---

## Вариант 5. Циклические внешние ключи отделов и сотрудников

**Нарушение:** ссылочная целостность и проблема порядка вставки: отдел ссылается на руководителя-сотрудника, а сотрудник — на отдел.

**Решение:** сделать оба внешних ключа отложенными. Предполагается, что таблицы уже созданы, а соответствующие ограничения можно заменить.

```sql
ALTER TABLE departments
    DROP CONSTRAINT IF EXISTS fk_departments_head;

ALTER TABLE departments
    ADD CONSTRAINT fk_departments_head
    FOREIGN KEY (head_id)
    REFERENCES employees (emp_id)
    DEFERRABLE INITIALLY DEFERRED;

ALTER TABLE employees
    DROP CONSTRAINT IF EXISTS fk_employees_department;

ALTER TABLE employees
    ADD CONSTRAINT fk_employees_department
    FOREIGN KEY (dept_id)
    REFERENCES departments (dept_id)
    DEFERRABLE INITIALLY DEFERRED;

BEGIN;

INSERT INTO departments (dept_id, head_id)
VALUES (1, 100);

INSERT INTO employees (emp_id, dept_id)
VALUES (100, 1);

COMMIT;
```

**Объяснение:** отложенные внешние ключи проверяются при `COMMIT`, поэтому обе связанные записи можно создать в одной транзакции. К моменту фиксации обе ссылки должны быть корректными. Типы и первичные ключи столбцов должны совпадать.

---

## Вариант 6. Удаление последней активной цены товара

**Нарушение:** процедурная и бизнес-целостность — для товара должна оставаться хотя бы одна активная цена.

**Решение:** триггер перед удалением. Для защиты от одновременного удаления цен блокируется строка товара.

```sql
CREATE OR REPLACE FUNCTION prevent_last_active_price_delete()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    -- Сериализуем изменения активных цен одного товара.
    PERFORM 1
    FROM products
    WHERE product_id = OLD.product_id
    FOR UPDATE;

    IF OLD.is_active = TRUE
       AND (
           SELECT COUNT(*)
           FROM prices
           WHERE product_id = OLD.product_id
             AND is_active = TRUE
       ) <= 1
    THEN
        RAISE EXCEPTION
            'Нельзя удалить последнюю активную цену товара %',
            OLD.product_id;
    END IF;

    RETURN OLD;
END;
$$;

CREATE TRIGGER trg_prevent_last_active_price_delete
BEFORE DELETE ON prices
FOR EACH ROW
EXECUTE FUNCTION prevent_last_active_price_delete();
```

**Объяснение:** если удаляемая строка является последней активной ценой товара, операция отменяется. Блокировка строки товара упорядочивает конкурентные удаления для одного товара. Все операции, которые могут менять `is_active` или добавлять цены, также желательно выполнять с блокировкой той же строки товара. Блокировка немного снижает параллельность операций с одним товаром.

---

## Вариант 7. Уникальный email только среди активных аккаунтов

**Нарушение:** сущностная целостность бизнес-правила: адрес электронной почты должен быть уникален только для неудалённых пользователей.

**Решение:** частичный уникальный индекс.

```sql
ALTER TABLE users
    DROP CONSTRAINT IF EXISTS users_email_key;

DROP INDEX IF EXISTS uq_users_email_active;

CREATE UNIQUE INDEX uq_users_email_active
    ON users (email)
    WHERE is_deleted = FALSE;
```

**Объяснение:** индекс проверяет уникальность только для строк, где `is_deleted = FALSE`. Удалённые аккаунты могут иметь такой же email. До создания индекса нужно устранить дубли среди активных пользователей. Если `email` может быть `NULL`, PostgreSQL допускает несколько таких значений; при необходимости запретить это, добавьте `NOT NULL`.

---

## Вариант 8. Итог заказа не обновляется после изменения позиции

**Нарушение:** процедурная целостность — триггер не обрабатывает все виды изменения `order_items`.

**Решение:** пересчитывать итог после `INSERT`, `UPDATE` и `DELETE`. При переносе позиции в другой заказ пересчитать оба заказа.

```sql
CREATE OR REPLACE FUNCTION recalculate_order_total()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        UPDATE orders
        SET total = (
            SELECT COALESCE(SUM(quantity * price), 0)
            FROM order_items
            WHERE order_id = NEW.order_id
        )
        WHERE order_id = NEW.order_id;

        RETURN NEW;

    ELSIF TG_OP = 'DELETE' THEN
        UPDATE orders
        SET total = (
            SELECT COALESCE(SUM(quantity * price), 0)
            FROM order_items
            WHERE order_id = OLD.order_id
        )
        WHERE order_id = OLD.order_id;

        RETURN OLD;

    ELSE
        UPDATE orders
        SET total = (
            SELECT COALESCE(SUM(quantity * price), 0)
            FROM order_items
            WHERE order_id = OLD.order_id
        )
        WHERE order_id = OLD.order_id;

        IF NEW.order_id IS DISTINCT FROM OLD.order_id THEN
            UPDATE orders
            SET total = (
                SELECT COALESCE(SUM(quantity * price), 0)
                FROM order_items
                WHERE order_id = NEW.order_id
            )
            WHERE order_id = NEW.order_id;
        ELSE
            UPDATE orders
            SET total = (
                SELECT COALESCE(SUM(quantity * price), 0)
                FROM order_items
                WHERE order_id = NEW.order_id
            )
            WHERE order_id = NEW.order_id;
        END IF;

        RETURN NEW;
    END IF;
END;
$$;

CREATE TRIGGER trg_recalculate_order_total
AFTER INSERT OR UPDATE OR DELETE ON order_items
FOR EACH ROW
EXECUTE FUNCTION recalculate_order_total();
```

**Объяснение:** триггер пересчитывает сумму по фактическим позициям, а не пытается вручную прибавлять или вычитать разницу. Поэтому учитываются вставка, изменение количества/цены, перенос позиции и удаление. Для интенсивной параллельной записи в один заказ следует дополнительно сериализовать изменения по строке заказа либо пересчитывать итог в отдельной процедуре с блокировкой заказа.

---

## Вариант 9. Изменение первичного ключа студента ломает связи

**Нарушение:** ссылочная целостность — внешний ключ в `grades` не обновляется вместе с первичным ключом.

**Решение:** включить `ON UPDATE CASCADE`.

```sql
ALTER TABLE grades
    DROP CONSTRAINT IF EXISTS fk_grades_student;

ALTER TABLE grades
    ADD CONSTRAINT fk_grades_student
    FOREIGN KEY (student_id)
    REFERENCES students (student_id)
    ON UPDATE CASCADE
    ON DELETE RESTRICT;
```

**Объяснение:** при изменении `students.student_id` СУБД автоматически обновит соответствующие `grades.student_id`. Это сохраняет связи. Обновление ключа затронет связанные строки и может вызвать блокировки. Если идентификаторы являются неизменяемыми техническими ключами, альтернативой будет запрет их изменения.

---

## Вариант 10. Одновременное применение двух видов скидки

**Нарушение:** доменная целостность — одновременно заполнены `discount_pct` и `discount_rub`, хотя разрешён только один способ скидки.

**Решение:** `CHECK` с функцией `num_nonnulls`.

```sql
ALTER TABLE coupons
    ADD CONSTRAINT chk_coupon_one_discount
    CHECK (num_nonnulls(discount_pct, discount_rub) = 1);

-- Дополнительная проверка диапазонов, если это соответствует правилам системы:
ALTER TABLE coupons
    ADD CONSTRAINT chk_coupon_discount_ranges
    CHECK (
        (discount_pct IS NULL OR discount_pct BETWEEN 0 AND 100)
        AND
        (discount_rub IS NULL OR discount_rub >= 0)
    );
```

**Объяснение:** `num_nonnulls(...) = 1` требует, чтобы ровно одно поле было заполнено. Если оба поля `NULL` или оба заполнены, запись отклоняется. Перед добавлением ограничений необходимо исправить старые некорректные строки.

---

## Вариант 11. Изменение и удаление записей журнала аудита

**Нарушение:** процедурная целостность и контроль доступа — журнал аудита можно переписать или удалить.

**Решение:** запретить `UPDATE` и `DELETE` триггером и отозвать соответствующие права у прикладной роли.

```sql
CREATE OR REPLACE FUNCTION deny_audit_log_changes()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    RAISE EXCEPTION 'Изменение и удаление записей audit_log запрещено';
END;
$$;

CREATE TRIGGER trg_audit_log_immutable
BEFORE UPDATE OR DELETE ON audit_log
FOR EACH ROW
EXECUTE FUNCTION deny_audit_log_changes();

-- Замените app_user на имя роли приложения.
REVOKE UPDATE, DELETE, TRUNCATE ON audit_log FROM app_user;
```

**Объяснение:** триггер блокирует изменение и удаление строк, а `REVOKE` не позволяет обычной роли выполнять эти операции. Владелец таблицы и суперпользователь обладают повышенными правами, поэтому доступ к ним нужно строго ограничить. Для надёжного аудита также следует отдельно защищать резервные копии и права на отключение триггеров.

---

## Вариант 12. Пересечение бронирований одной комнаты

**Нарушение:** бизнес- и транзакционная целостность — на одну комнату созданы пересекающиеся интервалы бронирования.

**Решение:** исключающее ограничение PostgreSQL. Диапазон задан как `[начало, конец)`: дата выезда не считается занятой ночью.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE bookings
    ADD CONSTRAINT chk_booking_dates
    CHECK (check_in < check_out);

ALTER TABLE bookings
    ADD CONSTRAINT ex_bookings_no_overlap
    EXCLUDE USING gist (
        room_id WITH =,
        daterange(check_in, check_out, '[)') WITH &&
    );
```

**Объяснение:** `&&` означает пересечение диапазонов. Ограничение запрещает пересекающиеся периоды для одной комнаты и корректно работает при параллельных попытках бронирования. Для `room_id` обычно требуется `NOT NULL`. Установка расширения и создание индекса требуют соответствующих прав; создание ограничения проверит и существующие бронирования.

---

## Вариант 13. Поиск и устранение «сиротских» платежей

**Нарушение:** ссылочная целостность — в `payments` есть ссылки на отсутствующие записи родительской таблицы. В примере предполагается, что `payments.order_id` ссылается на `orders.order_id`.

**Поиск сиротских строк:**

```sql
SELECT p.*
FROM payments AS p
LEFT JOIN orders AS o
    ON o.order_id = p.order_id
WHERE o.order_id IS NULL;
```

**После исправления или удаления некорректных платежей восстановить внешний ключ:**

```sql
ALTER TABLE payments
    ADD CONSTRAINT fk_payments_order
    FOREIGN KEY (order_id)
    REFERENCES orders (order_id)
    NOT VALID;

ALTER TABLE payments
    VALIDATE CONSTRAINT fk_payments_order;
```

**Объяснение:** запрос находит платежи, для которых не существует заказа. Перед проверкой нужно определить судьбу таких строк: исправить `order_id`, перенести данные или удалить ошибочные записи в соответствии с правилами учёта. `NOT VALID` позволяет добавить ограничение без немедленной полной проверки старых строк; `VALIDATE` выполняет эту проверку. После успешной проверки внешний ключ защищает новые изменения.

---

## Вариант 14. Сотрудник назначил руководителем самого себя

**Нарушение:** доменная и ссылочная целостность — недопустима самоссылка. Кроме того, возможны более длинные циклы подчинения.

**Запрет прямой самоссылки:**

```sql
ALTER TABLE employees
    ADD CONSTRAINT chk_employee_not_own_manager
    CHECK (manager_id IS NULL OR manager_id <> emp_id);
```

**Проверка уже существующих циклов в цепочке руководителей:**

```sql
WITH RECURSIVE hierarchy AS (
    SELECT
        emp_id AS start_id,
        manager_id AS current_manager,
        ARRAY[emp_id] AS visited,
        FALSE AS has_cycle
    FROM employees
    WHERE manager_id IS NOT NULL

    UNION ALL

    SELECT
        h.start_id,
        e.manager_id,
        h.visited || e.emp_id,
        e.emp_id = ANY(h.visited)
    FROM hierarchy AS h
    JOIN employees AS e
        ON e.emp_id = h.current_manager
    WHERE h.current_manager IS NOT NULL
      AND NOT h.has_cycle
)
SELECT DISTINCT start_id
FROM hierarchy
WHERE has_cycle;
```

**Объяснение:** `CHECK` не позволяет сотруднику указать руководителем самого себя. Рекурсивный запрос выявляет циклы из нескольких сотрудников. Одного `CHECK` недостаточно для запрета длинных циклов; если это обязательное правило, все изменения `manager_id` нужно выполнять через отдельную процедуру или триггер с проверкой цепочки и согласованной блокировкой затрагиваемых строк.

---

## Вариант 15. Пробелы в начале и конце артикула

**Нарушение:** доменная целостность — одинаковые артикулы могут храниться в разных строковых представлениях.

**Решение:** запретить пустые и обрамлённые пробелами значения.

```sql
ALTER TABLE products
    ADD CONSTRAINT chk_products_sku_trimmed
    CHECK (sku = BTRIM(sku) AND sku <> '');
```

**Объяснение:** `BTRIM` удаляет пробелы по краям строки. Ограничение отклонит значение `' KB-1 '` и пустую строку. Существующие некорректные значения нужно предварительно исправить. Если артикулы должны быть уникальными, дополнительно создайте `UNIQUE (sku)` после устранения дубликатов.

---

## Вариант 16. Списание без зачисления при переводе между счетами

**Нарушение:** транзакционная целостность — две части одного перевода выполнены неатомарно.

**Решение:** выполнять списание и зачисление в одной транзакции.

```sql
BEGIN;

-- Блокируем оба счёта в одинаковом порядке, чтобы снизить риск deadlock.
SELECT account_id, balance
FROM accounts
WHERE account_id IN (1, 2)
ORDER BY account_id
FOR UPDATE;

-- Списание. Если средств недостаточно, обновится 0 строк.
UPDATE accounts
SET balance = balance - 500
WHERE account_id = 1
  AND balance >= 500;

-- Приложение должно проверить, что списание изменило ровно одну строку.
-- Если нет — выполнить ROLLBACK, а не продолжать перевод.

UPDATE accounts
SET balance = balance + 500
WHERE account_id = 2;

-- Выполнять только после успешной проверки обеих операций.
COMMIT;
```

**Объяснение:** транзакция обеспечивает атомарность: обе операции фиксируются вместе или обе отменяются. В приложении необходимо проверить количество изменённых строк и вызвать `ROLLBACK`, если счёт не найден или средств недостаточно. Блокировка строк не позволяет параллельным переводам одновременно менять один и тот же баланс. Счета блокируются по возрастанию `account_id`, чтобы уменьшить вероятность взаимной блокировки.

---

## Вариант 17. Недопустимый переход статуса документа

**Нарушение:** процедурная целостность — нарушен порядок переходов между состояниями документа.

**Решение:** триггер проверяет допустимые переходы. В примере разрешены `draft → approved → archived`.

```sql
CREATE OR REPLACE FUNCTION check_doc_status_transition()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF NEW.status IS DISTINCT FROM OLD.status THEN
        IF NOT (
            (OLD.status = 'draft' AND NEW.status = 'approved')
            OR
            (OLD.status = 'approved' AND NEW.status = 'archived')
        ) THEN
            RAISE EXCEPTION
                'Недопустимый переход статуса: % -> %',
                OLD.status, NEW.status;
        END IF;
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_doc_status_transition
BEFORE UPDATE OF status ON docs
FOR EACH ROW
EXECUTE FUNCTION check_doc_status_transition();
```

**Объяснение:** триггер разрешает только переходы, перечисленные в условии. Переход `draft → archived` будет отклонён. Если в системе нужны отмена, возврат на доработку или другие состояния, их следует явно добавить в список разрешённых переходов.

---

## Вариант 18. Оклад руководителя ниже оклада подчинённого

**Нарушение:** бизнес- и процедурная целостность — нарушено межстрочное правило сравнения зарплат.

**Решение:** триггер проверяет руководителя при изменении оклада. Для защиты от одновременных изменений блокируется строка руководителя. Предполагается, что `employees.manager_id` указывает на `employees.emp_id`.

```sql
CREATE OR REPLACE FUNCTION check_manager_salary()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
    manager_salary NUMERIC;
    has_subordinates BOOLEAN;
BEGIN
    IF NEW.manager_id IS NOT NULL THEN
        SELECT salary
        INTO manager_salary
        FROM employees
        WHERE emp_id = NEW.manager_id
        FOR UPDATE;

        IF manager_salary IS NOT NULL
           AND manager_salary < NEW.salary
        THEN
            RAISE EXCEPTION
                'Оклад сотрудника не может быть выше оклада руководителя';
        END IF;
    END IF;

    SELECT EXISTS (
        SELECT 1
        FROM employees
        WHERE manager_id = NEW.emp_id
          AND emp_id <> NEW.emp_id
          AND salary > NEW.salary
    )
    INTO has_subordinates;

    IF has_subordinates THEN
        RAISE EXCEPTION
            'Оклад руководителя не может быть ниже оклада подчинённого';
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_check_manager_salary
BEFORE INSERT OR UPDATE OF salary, manager_id ON employees
FOR EACH ROW
EXECUTE FUNCTION check_manager_salary();
```

**Объяснение:** проверяются обе стороны правила: новый оклад сотрудника сравнивается с окладом его руководителя, а новый оклад руководителя — с окладами его подчинённых. Блокировка строки руководителя помогает сериализовать конкурирующие изменения для одной управленческой связи. Для строгой гарантии при сложных массовых изменениях нужно проводить все изменения зарплат в единой процедуре с единым порядком блокировок; обычный построчный триггер не заменяет такую процедуру при любых сценариях конкурентной записи.

---

## Вариант 19. Условная обязательность номера места

**Нарушение:** доменная целостность — наличие `seat_no` зависит от типа билета.

**Решение:**

```sql
ALTER TABLE tickets
    ALTER COLUMN ticket_type SET NOT NULL;

ALTER TABLE tickets
    ADD CONSTRAINT chk_ticket_seat_by_type
    CHECK (
        (ticket_type = 'standing' AND seat_no IS NULL)
        OR
        (ticket_type = 'seated' AND seat_no IS NOT NULL)
    );
```

**Объяснение:** для стоячего билета номер места должен отсутствовать, а для сидячего — быть заполнен. `NOT NULL` для `ticket_type` важен: иначе логическое выражение `CHECK` может дать `NULL`, что не считается нарушением ограничения. Перед добавлением правила нужно исправить старые строки с неподходящими сочетаниями.

---

## Вариант 20. Запрет изменения суммы оплаченного счёта

**Нарушение:** бизнес- и процедурная целостность — сумма уже оплаченного счёта должна оставаться неизменной.

**Решение:** триггер запрещает менять `amount`, если до обновления счёт уже был оплачен.

```sql
CREATE OR REPLACE FUNCTION prevent_paid_invoice_amount_change()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF OLD.is_paid = TRUE
       AND NEW.amount IS DISTINCT FROM OLD.amount
    THEN
        RAISE EXCEPTION
            'Нельзя менять сумму уже оплаченного счёта';
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_paid_invoice_amount_immutable
BEFORE UPDATE OF amount ON invoices
FOR EACH ROW
EXECUTE FUNCTION prevent_paid_invoice_amount_change();
```

**Объяснение:** сумма может быть изменена до оплаты. После того как `is_paid` уже стал `TRUE`, изменение суммы блокируется. Если в рамках одной команды счёт одновременно переводится в оплаченный статус и меняется его сумма, данный вариант разрешит изменение, поскольку до обновления счёт ещё не был оплачен. Если это запрещено правилами организации, условие следует дополнить проверкой `NEW.is_paid`.

---

## Вариант 21. Удаление полных дубликатов и добавление первичного ключа

**Нарушение:** сущностная целостность — у строк `order_items` нет уникального идентификатора, поэтому полные дубликаты невозможно отличить по значениям столбцов.

**Решение:** удалить повторения, оставив по одной строке каждого набора значений, затем добавить технический первичный ключ.

```sql
-- В примере перечислены типовые поля таблицы.
DELETE FROM order_items AS oi
USING order_items AS duplicate
WHERE oi.ctid > duplicate.ctid
  AND oi.order_id IS NOT DISTINCT FROM duplicate.order_id
  AND oi.product_id IS NOT DISTINCT FROM duplicate.product_id
  AND oi.quantity IS NOT DISTINCT FROM duplicate.quantity
  AND oi.price IS NOT DISTINCT FROM duplicate.price;

ALTER TABLE order_items
    ADD COLUMN item_id BIGINT GENERATED ALWAYS AS IDENTITY;

ALTER TABLE order_items
    ADD CONSTRAINT pk_order_items PRIMARY KEY (item_id);
```

**Важно:** если в таблице есть другие значимые поля, их тоже нужно включить в сравнение, иначе разные строки могут быть ошибочно признаны дубликатами. `ctid` подходит для разовой очистки, но не является постоянным идентификатором строки.

**Объяснение:** из каждой группы одинаковых строк остаётся одна. Затем `item_id` получает уникальное значение для каждой записи и становится первичным ключом. Добавление первичного ключа потребует блокировки таблицы на время операции.

---

## Вариант 22. Превышение допустимого веса товаров на полке

**Нарушение:** бизнес- и процедурная целостность — суммарный вес товаров на одной полке превышает 500 кг.

**Решение:** триггер проверяет суммарный вес при вставке и изменении. Строка полки блокируется, чтобы параллельные операции для одной полки не прошли проверку одновременно. Предполагается наличие таблицы `shelves` с ключом `shelf_id`.

```sql
CREATE OR REPLACE FUNCTION check_shelf_total_weight()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
    current_weight NUMERIC;
BEGIN
    PERFORM 1
    FROM shelves
    WHERE shelf_id = NEW.shelf_id
    FOR UPDATE;

    IF TG_OP = 'INSERT' THEN
        SELECT COALESCE(SUM(weight), 0)
        INTO current_weight
        FROM warehouse
        WHERE shelf_id = NEW.shelf_id;
    ELSE
        SELECT COALESCE(SUM(weight), 0)
        INTO current_weight
        FROM warehouse
        WHERE shelf_id = NEW.shelf_id
          AND ctid <> OLD.ctid;
    END IF;

    IF current_weight + NEW.weight > 500 THEN
        RAISE EXCEPTION
            'Превышена допустимая нагрузка полки %',
            NEW.shelf_id;
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_check_shelf_weight
BEFORE INSERT OR UPDATE ON warehouse
FOR EACH ROW
EXECUTE FUNCTION check_shelf_total_weight();
```

**Объяснение:** при обновлении из суммы исключается старая версия изменяемой строки, после чего учитывается её новый вес. Блокировка строки `shelves` сериализует изменения товаров на одной полке. Все операции, меняющие состав полки, должны использовать эту же блокировку. Для переноса записи между полками требуется блокировать обе строки полок в одинаковом порядке; в простом учебном решении такой перенос лучше выполнять отдельной транзакционной процедурой.

---

## Вариант 23. Недопустимая дата рождения

**Нарушение:** доменная целостность — дата рождения находится за пределами допустимого диапазона.

**Решение:**

```sql
ALTER TABLE users
    ADD CONSTRAINT chk_users_birth_date
    CHECK (
        birth_date BETWEEN DATE '1900-01-01' AND CURRENT_DATE
    );
```

**Объяснение:** ограничение запрещает даты ранее 1 января 1900 года и даты из будущего на момент проверки строки. В PostgreSQL выражения с `CURRENT_DATE` в `CHECK` не подходят для правила, которое должно автоматически меняться с течением времени: значение проверяется при вставке или обновлении строки, но не перепроверяется ежедневно. Для строгого динамического контроля будущей даты используйте триггер или проверку в прикладной логике. Если дата рождения обязательна, отдельно задайте `NOT NULL`.

---

## Вариант 24. Несколько активных тарифов у одного пользователя

**Нарушение:** сущностная и бизнес-целостность — у пользователя может быть только одна активная подписка.

**Решение:**

```sql
CREATE UNIQUE INDEX uq_subscriptions_one_active_per_user
    ON subscriptions (user_id)
    WHERE status = 'active';
```

**Объяснение:** уникальный индекс применяется только к активным подпискам. Неактивных подписок у пользователя может быть сколько угодно. До создания индекса необходимо оставить не более одной активной подписки на каждого пользователя. Если `user_id` может быть `NULL`, стоит дополнительно запретить `NULL` для этого поля.

---

## Вариант 25. Перенос товаров в категорию «Без категории»

**Нарушение:** ссылочная целостность — при удалении категории товар должен сохранить связь с существующей категорией по умолчанию, а не удаляться.

**Решение:** создать категорию с `ID = 0`, назначить значение по умолчанию и использовать `ON DELETE SET DEFAULT`.

```sql
-- Сначала должна существовать категория по умолчанию.
INSERT INTO categories (category_id, name)
VALUES (0, 'Без категории')
ON CONFLICT (category_id) DO NOTHING;

ALTER TABLE products
    ALTER COLUMN category_id SET DEFAULT 0;

ALTER TABLE products
    DROP CONSTRAINT IF EXISTS fk_products_category;

ALTER TABLE products
    ADD CONSTRAINT fk_products_category
    FOREIGN KEY (category_id)
    REFERENCES categories (category_id)
    ON DELETE SET DEFAULT
    ON UPDATE CASCADE;
```

**Объяснение:** при удалении категории PostgreSQL устанавливает товарам `category_id = 0`. Внешний ключ требует, чтобы категория с таким ID существовала. Поэтому сначала создаётся категория «Без категории». Удаление категории вызовет обновление связанных товаров и может заблокировать их строки.

---

## Вариант 26. Суммарная занятость сотрудника выше 100%

**Нарушение:** бизнес- и процедурная целостность — сумма `allocation_pct` по всем проектам одного сотрудника превышает 100%.

**Решение:** триггер блокирует строку сотрудника и проверяет общую сумму после учёта новой версии строки.

```sql
CREATE OR REPLACE FUNCTION check_employee_allocation()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
    total_pct NUMERIC;
BEGIN
    PERFORM 1
    FROM employees
    WHERE emp_id = NEW.emp_id
    FOR UPDATE;

    IF TG_OP = 'INSERT' THEN
        SELECT COALESCE(SUM(allocation_pct), 0)
        INTO total_pct
        FROM projects
        WHERE emp_id = NEW.emp_id;
    ELSE
        SELECT COALESCE(SUM(allocation_pct), 0)
        INTO total_pct
        FROM projects
        WHERE emp_id = NEW.emp_id
          AND ctid <> OLD.ctid;
    END IF;

    IF total_pct + NEW.allocation_pct > 100 THEN
        RAISE EXCEPTION
            'Суммарная занятость сотрудника % превышает 100%%',
            NEW.emp_id;
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_check_employee_allocation
BEFORE INSERT OR UPDATE ON projects
FOR EACH ROW
EXECUTE FUNCTION check_employee_allocation();
```

**Объяснение:** триггер суммирует занятость по сотруднику, исключает старую версию строки при обновлении и добавляет новое значение. Блокировка строки сотрудника не позволяет двум параллельным операциям для него одновременно пройти проверку по одному и тому же старому итогу. Для переноса записи между сотрудниками требуется блокировать обе строки сотрудников в едином порядке.

---

## Вариант 27. Комментарий ссылается на комментарий другой статьи

**Нарушение:** ссылочная и бизнес-целостность — одного `parent_comment_id` недостаточно, чтобы проверить принадлежность родительского комментария той же статье.

**Решение:** создать составной уникальный ключ и составной внешний ключ.

```sql
ALTER TABLE comments
    ADD CONSTRAINT uq_comments_article_comment
    UNIQUE (article_id, comment_id);

ALTER TABLE comments
    ADD CONSTRAINT fk_comments_parent_same_article
    FOREIGN KEY (article_id, parent_comment_id)
    REFERENCES comments (article_id, comment_id);
```

**Объяснение:** внешний ключ проверяет одновременно `article_id` и `parent_comment_id`. Поэтому родительский комментарий должен принадлежать той же статье. Для корневых комментариев `parent_comment_id` может быть `NULL`; если это допустимо, составной внешний ключ не мешает такой записи. Существующие некорректные связи нужно исправить до добавления ограничения.

---

## Вариант 28. Несколько отзывов пользователя на один товар

**Нарушение:** сущностная и бизнес-целостность — один пользователь может многократно влиять на рейтинг одного товара.

**Решение:**

```sql
ALTER TABLE reviews
    ADD CONSTRAINT uq_reviews_user_product
    UNIQUE (user_id, product_id);
```

**Объяснение:** комбинация пользователя и товара может встречаться только один раз. Это не позволит одному пользователю создать несколько отзывов на один товар. Перед добавлением ограничения нужно объединить, удалить или иным образом обработать уже существующие дубликаты. Если поля допускают `NULL`, следует отдельно решить, разрешены ли такие значения; для обычного сценария `user_id` и `product_id` должны быть `NOT NULL`.

---

## Вариант 29. Изменение курса валюты пересчитывает старые отчёты

**Нарушение:** ошибка проектирования и бизнес-целостности. Исторический отчёт зависит от изменяемого значения справочника курса. Ссылка на текущий курс не сохраняет курс, применённый в момент формирования отчёта.

**Решение:** фиксировать использованный курс и рассчитанную сумму непосредственно в записи отчёта или его строке.

```sql
-- Пример для таблицы строк отчёта.
ALTER TABLE report_items
    ADD COLUMN IF NOT EXISTS currency_rate_used NUMERIC(18, 8),
    ADD COLUMN IF NOT EXISTS amount_in_report_currency NUMERIC(18, 2);

-- При создании новой строки отчёта приложение или процедура
-- получает текущий курс и сохраняет оба значения:
INSERT INTO report_items (
    report_id,
    amount_original,
    currency_code,
    currency_rate_used,
    amount_in_report_currency
)
VALUES (
    1,
    100.00,
    'EUR',
    1.08000000,
    108.00
);
```

**Объяснение:** `currency_rate_used` хранит курс, фактически применённый при создании отчёта, а `amount_in_report_currency` — рассчитанную сумму. Изменение справочника курсов больше не меняет исторические результаты. Для аудита полезно также сохранять дату курса и источник. Если отчёты должны пересчитываться по специальной команде, это следует делать явно, сохраняя историю версий, а не автоматически при изменении справочника.

---

## Вариант 30. Оценка выставлена студенту не из группы ведомости

**Нарушение:** ссылочная и бизнес-целостность — студент должен состоять в той же группе, которая указана в ведомости.

**Решение:** триггер перед вставкой или изменением результата сравнивает группу студента и группу ведомости.

```sql
CREATE OR REPLACE FUNCTION check_exam_result_group()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
    student_group_id BIGINT;
    sheet_group_id BIGINT;
BEGIN
    SELECT group_id
    INTO student_group_id
    FROM students
    WHERE student_id = NEW.student_id;

    SELECT group_id
    INTO sheet_group_id
    FROM exam_sheets
    WHERE sheet_id = NEW.sheet_id;

    IF student_group_id IS NULL OR sheet_group_id IS NULL THEN
        RAISE EXCEPTION
            'Студент или ведомость не найдены';
    END IF;

    IF student_group_id <> sheet_group_id THEN
        RAISE EXCEPTION
            'Студент не относится к группе, указанной в ведомости';
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_check_exam_result_group
BEFORE INSERT OR UPDATE OF student_id, sheet_id ON exam_results
FOR EACH ROW
EXECUTE FUNCTION check_exam_result_group();
```

**Объяснение:** перед сохранением оценки триггер получает группу студента и группу ведомости. Если они различаются или одна из записей не найдена, операция отменяется. Для полной защиты от конкурентного изменения `students.group_id` или `exam_sheets.group_id` эти строки следует блокировать `FOR KEY SHARE`/`FOR UPDATE` в триггере либо запретить менять группу после появления результатов. Также желательно иметь обычные внешние ключи от `exam_results.student_id` и `exam_results.sheet_id` к соответствующим таблицам.

---

# Общие выводы

1. **Сущностная целостность** обеспечивается первичными ключами, `UNIQUE` и уникальными индексами.
2. **Доменная целостность** задаётся типами данных, `NOT NULL`, `CHECK` и ограничениями допустимых значений.
3. **Ссылочная целостность** обеспечивается внешними ключами и корректным выбором действий `ON DELETE` и `ON UPDATE`.
4. **Транзакционная целостность** требует выполнять связанные операции в одной транзакции, использовать блокировки и проверять результат обновления.
5. **Процедурная целостность** поддерживается триггерами и процедурами, когда правило зависит от нескольких строк или требует проверки последовательности действий.

## Важные замечания перед запуском

- Сначала проверьте реальные имена ограничений через `\d имя_таблицы` в `psql` или через системный каталог PostgreSQL.
- Перед добавлением `UNIQUE`, `CHECK`, внешних ключей и исключающих ограничений устраните уже имеющиеся нарушения.
- `CHECK` не заменяет `NOT NULL`: выражение, которое возвращает `NULL`, обычно не считается нарушением `CHECK`.
- Триггеры с проверкой сумм и количества строк должны учитывать конкурентные транзакции. Для этого в примерах используются блокировки родительских строк; все пути изменения данных должны соблюдать тот же порядок блокировок.
- `ctid` используется только для разовой очистки дубликатов и не должен применяться как постоянный первичный ключ.
- Имена таблиц и столбцов в условии местами не заданы полностью. Если в вашей базе они отличаются, замените их на фактические имена, сохраняя смысл ограничений и проверок.
