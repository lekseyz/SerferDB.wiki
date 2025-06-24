# Обзор архитектуры библиотеки
SerferDB разделена на пакеты `core` и `api`.

`core` содержит основные структурные и функциональные блоки проекта:
- `core.search` содержит интерфейс `Searcher` и классы `Key` `Value`, с которыми он работает
  - `core.search.btree` реализация интерфейса `Searcher`
- `core.page` интерфейсы (`Page`, `PageDumper') и константы для страничного представления данных
- `core.memory` реализация `DiskPageDumper` интерфейса `PageDumper` для сохранения страниц на диск
- `core.exception` низкоуровневые классы исключений при работе с SerferDB

`api` предоставляет интерфейсы и классы для работы с базой данных
- `api.SEntity` класс-обертка для значений в базе данных
- `api.Serfer` интерфейс с методами для доступа к базе данных
- `api.SerferStorage` реализация интерфейса `api.Serfer` и методы фабрики `open(String filename)` `openOrCreate(String filename)` `create(String filename)`
- `api.STypes` перечисление типов совместимых с `api.SEntity`