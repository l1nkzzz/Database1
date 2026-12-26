Структура базы данных
База данных разработана в SQLite и приведена к третьей нормальной форме (3NF).

Таблицы
category — категории товаров (Детская, Женская, Мужская верхняя одежда)
subcategory — подкатегории (Куртки, Парки, Плащи, Пуховики, Пальто)
factory — производители
size — размеры (40–60 для взрослых, 98–164 для детских)
role — роли пользователей (Администратор, Менеджер, Авторизованный пользователь)
user — пользователи системы
product — товары (модели верхней одежды)
stock_item — складские остатки по размерам
order — заказы
order_item — позиции заказов
Связи
category 1—N subcategory
category 1—N product
subcategory 1—N product
factory 1—N product
role 1—N user
user 1—N order
product 1—N stock_item
size 1—N stock_item
product 1—N order_item
size 1—N order_item
order 1—N order_item
