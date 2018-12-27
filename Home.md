# Решение задач ЕГЭ по информатике на языке Java (kege4.doc)
Условия задач взяты с сайт [К. Ю. Полякова](http://kpolyakov.spb.ru/)

## Пример задания:
**Р-01.** _Рассматривается множество целых чисел, принадлежащих отрезку_ [1033; 7737], которые делятся на 5 и не делятся на 11, 17, 19 и 23. _Найдите количество таких чисел и максимальное из них. В ответе запишите два числа через пробел: сначала количество, затем максимальное число._

## Вариант решения №1

**Шаг 1.** Создадим две константы для хранения крайних чисел отрезка:
```java
final int startValue = 1033;
final int endValue = 7737;
```
**Шаг 2.** Создадим экземпляр класса **IntSummaryStatistics** (учитывая все условия задачи):
```java
final IntSummaryStatistics stats = IntStream.range(startValue, endValue + 1)
        .filter(num -> num % 5 == 0)
        .filter(num -> num % 11 != 0)
        .filter(num -> num % 17 != 0)
        .filter(num -> num % 19 != 0)
        .filter(num -> num % 23 != 0)
        .summaryStatistics();
```
**Шаг 3.** После того как вся необходимая статистика будет собрана можно получить и вывести ответ:
```java
final long count = stats.getCount();
final long max = stats.getMax();
System.out.println(count + " " + max);
```

Полный код решения доступен [по ссылке](https://github.com/mskorotkov/kege4.doc-java/blob/master/Solutions/Example1_1.java).

## Вариант решения №2
**Шаг 1.** Создадим две константы для хранения крайних чисел отрезка:
```java
final int startValue = 1033;
final int endValue = 7737;
```

**Шаг 2.** Чередой функций **filter()** сделаем выборку данных **IntStream** (учитывая все условия задачи), а вызовом функции **count()** найдём искомое количество:
```java
final long count = IntStream.range(startValue, endValue + 1)
        .filter(num -> num % 5 == 0)
        .filter(num -> num % 11 != 0)
        .filter(num -> num % 17 != 0)
        .filter(num -> num % 19 != 0)
        .filter(num -> num % 23 != 0)
        .count();
```

**Шаг 3.** Чередой функций **filter()** сделаем выборку данных **IntStream** (учитывая все условия задачи), а вызовом функции **max()** найдём искомый максимум:
```java
final int max = IntStream.range(startValue, endValue + 1)
        .filter(num -> num % 5 == 0)
        .filter(num -> num % 11 != 0)
        .filter(num -> num % 17 != 0)
        .filter(num -> num % 19 != 0)
        .filter(num -> num % 23 != 0)
        .max().orElse(0);
```

**Шаг 4.** После того как все значения были найдены можно вывести ответ:
```java
System.out.println(count + " " + max);
```
Полный код решения доступен [по ссылке](https://github.com/mskorotkov/kege4.doc-java/blob/master/Solutions/Example1_2.java).

## Вариант решения №3
**Шаг 1.** Создадим функцию проверки числа на соответствие условиям задачи:
```java
private static boolean check(final int num) {
    return (num % 5 == 0) && (num % 11 != 0) && (num % 17 != 0) && (num % 19 != 0) && (num % 23 != 0);
}
```

**Шаг 2.** Создадим две константы для хранения крайних чисел отрезка:
```java
final int startValue = 1033;
final int endValue = 7737;
```

**Шаг 3.** Создадим переменные _count_ и _max_ с начальным значением 0 (ноль):
```java
int count = 0;
int max = 0;
```

**Шаг 4.** При помощи цикла **for** организуем перебор всех целых чисел от _startValue_ до _endValue_ (включительно).  Функцией **check()** проверим каждое из чисел:
```java
for (int num = startValue; num <= endValue; num++) {
    if (check(num)) {
        count++;
        if (num > max) {
            max = num;
        }
    }
}
```
Т.к. числа перебираются в порядке возрастания, то проверку `if (num > max) { ...` можно не выполнять:
```java
for (int num = startValue; num <= endValue; num++) {
    if (check(num)) {
        count++;       
        max = num;
    }
}
```
**Шаг 5.** После того как все значения были найдены можно вывести ответ:
```java
System.out.println(count + " " + max);
```

Полный код решения доступен [по ссылке](https://github.com/mskorotkov/kege4.doc-java/blob/master/Solutions/Example1_3.java).
