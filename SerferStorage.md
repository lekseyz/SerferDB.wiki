# SerferStorage

`SerferStorage` — это основная точка доступа к key-value хранилищу, реализованному на основе B-дерева с дисковой страницевой организацией. Класс реализует интерфейс `Serfer` и предоставляет API для работы с сериализованными сущностями `SEntity`.

## Назначение

`SerferStorage` предназначен для:

- хранения и извлечения сериализованных значений (`SEntity`) по строковому ключу,
- управления временем жизни хранилища (создание, открытие, удаление),
- безопасной работы с диском через `PageDumper`.

## Основные методы
### Данные
``` java
void insert(String key, SEntity value)
```
Добавляет или обновляет значение по ключу.
``` java
SEntity get(String key)
```
Возвращает значение по ключу или выбрасывает `IllegalArgumentException`, если ключ не найден.
``` java
Optional<SEntity> tryGet(String key)
```
Возвращает `Optional` с результатом, если ключ найден, иначе `Optional.empty()`.
``` java
boolean delete(String key)
```
Удаляет ключ из хранилища, если он существует.
``` java 
boolean contains(String key)
```
Проверяет наличие ключа в хранилище.

### Управление хранилищем
``` java
void flush()
```
Сохраняет изменения и закрывает внутренний `PageDumper`. После вызова объект становится недееспособным до повторного открытия. Может выбросить `StorageAccessException`.
``` java
void freeStorage() throws IOException
```
Удаляет файл хранилища с диска.

## Статические фабричные методы
``` java
static Serfer open(String filename)
```
Открывает существующее хранилище. Выбрасывает `StorageNotFoundException`, если файл отсутствует.
``` java
static Serfer openOrCreate(String filename)
```
Открывает хранилище или создаёт новое, если файл не существует.
``` java
static Serfer create(String filename)
```
Создаёт новое хранилище. Выбрасывает `StorageAlreadyExistsException`, если файл уже существует.
``` java
static void freeStorage(String filename)
```
Удаляет указанный файл хранилища. Выбрасывает `StorageNotFoundException`, если файл не найден.

## Пример использования
``` java
Serfer store = SerferStorage.openOrCreate("db.serf");

// Сохранение значений
store.insert("temperature", SEntity.of(22));
store.insert("status", SEntity.of("online"));

// Чтение
int temp = store.get("temperature").asInt().orElseThrow();
String status = store.get("status").asString().orElse("offline");

// Проверка
if (store.contains("temperature")) {
    store.delete("temperature");
}

// Завершение
store.flush();
```