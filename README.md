В проекте лежат:
csv файлы - таблицы
папка image - со скринами

Доброго дня, Сона, меня зовут Гончарова Ольга, я студент Науки о данных, хочу представить мое первое домашнее задание. 
Деление на таблицы/группы я производила из расчета необходимости привести к НФ-3, но полный переход провести не осилила.
Поняла что словарями должны быть все данные, которые дают повторяющиеся значения, например бренды, статусы заказов. 
Этот процесс несколько меня затормозил и я решила ограничить выборку словарей(поскольку данные у нас тоже приближенные 
к действительным). Уже после формирования окончательных скриптов я поняла что остался аппендикс в виде ключа 
transaction_items_id в таблице transaction_items.  В связи с чем при подключении таблицы к Бобру выводится ошибка.

Была исправлена ошибка направления подключения одной таблицы к другой:
это исрпавленный код ALTER TABLE "customers" ADD FOREIGN KEY ("address_id") REFERENCES "address_dict" ("address_id");
На скрине в папке image можно его увидеть, так же как и вариант до( названия таблиц наоборот расположены)

Также исправлен в процессе тестирования запросы по созданию таблиц. Ниже приведу актцвльную версию

CREATE TABLE "brand_dict" (
  "brand_id" varchar PRIMARY KEY,
  "brand" varchar
);

CREATE TABLE "status_order_dict" (
  "status_id" varchar PRIMARY KEY,
  "order_status" varchar
);

CREATE TABLE "transaction_items" (
  "transaction_items_id" varchar PRIMARY KEY,
  "transaction_id" varchar,
  "product_id" varchar,
  "unit_price" varchar
);


CREATE TABLE "products" (
  "product_id" varchar PRIMARY KEY,
  "brand_id" varchar,
  "product_line" varchar,
  "product_class" varchar,
  "product_size" varchar
);

CREATE TABLE "address_dict" (
  "address_id" varchar PRIMARY KEY,
  "address" varchar,
  "postcode" varchar,
  "state" varchar,
  "country" varchar,
  "property_valuation" varchar
);

CREATE TABLE "customers" (
  "customer_id" varchar PRIMARY KEY,
  "first_name" varchar,
  "last_name" varchar,
  "gender" varchar,
  "DOB" varchar,
  "job_title" varchar,
  "address_id" varchar
);

CREATE TABLE "orders" (
  "transaction_id" varchar PRIMARY KEY,
  "customer_id" varchar,
  "transaction_date" varchar,
  "order_status_id" varchar
);


ALTER TABLE "customers" ADD FOREIGN KEY ("address_id") REFERENCES "address_dict" ("address_id");

ALTER TABLE "products" ADD FOREIGN KEY ("brand_id") REFERENCES "brand_dict" ("brand_id");

ALTER TABLE "orders" ADD FOREIGN KEY ("order_status_id") REFERENCES "status_order_dict" ("status_id");

ALTER TABLE "orders" ADD FOREIGN KEY ("customer_id") REFERENCES "customers" ("customer_id"); 

ALTER TABLE "transaction_items" ADD FOREIGN KEY ("product_id") REFERENCES "products" ("product_id");

ALTER TABLE "transaction_items" ADD FOREIGN KEY ("transaction_id") REFERENCES "orders" ("transaction_id");


