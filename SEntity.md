# SEntity
Класс `SEntity` предоставляет универсальный способ сериализовать и десериализовать значения Java типов в двоичное представление и обратно. Используется как универсальное значение в key-value хранилище.

## Назначение
SEntity инкапсулирует типизированное значение и предоставляет:

- удобную обёртку для создания из Java-типов,
- методы безопасного извлечения значений,
- сериализацию и десериализацию с сохранением типа.

## Фабричные методы

``` java
public static SEntity of(int value)
```
Метод для создания `SEntity` из целочисленного значения.

``` java
public static SEntity of(String value)
```
Метод для создания `SEntity` из строкового значения.

## Преобразование в Java-типы

Методы возвращают `Optional`, так как преобразование может быть невозможно (например, попытка извлечь `int` из строки).
``` java
public Optional<Integer> asInt()
```
Возвращает значение, если оно было создано как `int`.
``` java
public Optional<String> asString()
```
Возвращает значение, если оно было создано как `String`.

## Сериализация и десериализация
``` java
public static byte[] serialize(SEntity entity)
```
Сериализует `SEntity` в массив байт. Первый байт — маркер типа (1 — `Int`, 2 — `String`), далее — полезные данные.
``` java
public static SEntity deserialize(byte[] bytes)
```
Восстанавливает объект `SEntity` из массива байт, предполагая, что первый байт кодирует тип.
## Получение типа
``` java 
public STypes getType()
```
Возвращает тип значения (`Int`, `String`).

## Пример использования
``` java
SEntity e1 = SEntity.of(42);
SEntity e2 = SEntity.of("example");

int value = e1.asInt().orElseThrow();
String str = e2.asString().orElse("default");

byte[] serialized = SEntity.serialize(e1);
SEntity restored = SEntity.deserialize(serialized);
```