# Решение задач ЕГЭ по информатике на языке Java (kege4.doc)
Условие задачи взято с сайт [К. Ю. Полякова](http://kpolyakov.spb.ru/)

## Пример задания:
**Р-01.** _Рассматривается множество целых чисел, принадлежащих отрезку_ [1033; 7737], которые делятся на 5 и не делятся на 11, 17, 19 и 23. _Найдите количество таких чисел и максимальное из них. В ответе запишите два числа через пробел: сначала количество, затем максимальное число._

## Вариант решения №1
**Шаг 1.** Создадим **IntStream** со значениями от 1033 до 7737. Чередой операций **filter()** сделаем выборку чисел (учитывая все условия задачи), а вызовом операции **summaryStatistics()** создадим экземпляр класса **IntSummaryStatistics**:
```java
IntSummaryStatistics stats = IntStream.rangeClosed(1033, 7737)
        .filter(num -> num % 5 == 0)
        .filter(num -> num % 11 != 0)
        .filter(num -> num % 17 != 0)
        .filter(num -> num % 19 != 0)
        .filter(num -> num % 23 != 0)
        .summaryStatistics();
```

**Шаг 2.** После того как вся необходимая статистика будет собрана можно получить и вывести ответ:
```java
long count = stats.getCount();
long max = stats.getMax();
System.out.println(count + " " + max);
```

Полный код решения доступен [по ссылке](https://github.com/mskorotkov/kege4.doc-java/blob/master/Solutions/Example1_1.java).

## Вариант решения №2
**Шаг 1.** Создадим **IntStream** со значениями от 1033 до 7737. Чередой операций **filter()** сделаем выборку чисел (учитывая все условия задачи), а вызовом операции **count()** найдём их количество:
```java
long count = IntStream.rangeClosed(1033, 7737)
        .filter(num -> num % 5 == 0)
        .filter(num -> num % 11 != 0)
        .filter(num -> num % 17 != 0)
        .filter(num -> num % 19 != 0)
        .filter(num -> num % 23 != 0)
        .count();
```

**Шаг 2.** Создадим **IntStream** со значениями от 1033 до 7737. Чередой операций **filter()** сделаем выборку чисел (учитывая все условия задачи), а вызовом операции **max()** найдём максимальное из них:
```java
int max = IntStream.range(startValue, endValue + 1)
        .filter(num -> num % 5 == 0)
        .filter(num -> num % 11 != 0)
        .filter(num -> num % 17 != 0)
        .filter(num -> num % 19 != 0)
        .filter(num -> num % 23 != 0)
        .max().orElse(0);
```

**Шаг 3.** После того как все значения будут найдены можно вывести ответ:
```java
System.out.println(count + " " + max);
```
Полный код решения доступен [по ссылке](https://github.com/mskorotkov/kege4.doc-java/blob/master/Solutions/Example1_2.java).

## Вариант решения №3
**Шаг 1.** Создадим метод проверки числа на соответствие условиям задачи:
```java
private static boolean check(int num) {
    return (num % 5 == 0) && (num % 11 != 0) && (num % 17 != 0) && (num % 19 != 0) && (num % 23 != 0);
}
```

**Шаг 2.** Создадим переменные _count_ и _max_ с начальным значением 0 (ноль):
```java
int count = 0;
int max = 0;
```

**Шаг 3.** При помощи цикла **for** организуем перебор всех целых чисел от 1033 до 7737.  Функцией **check()** проверим каждое из чисел:
```java
for (int num = 1033; num <= 7737; num++) {
    if (check(num)) {
        count++;
        if (num > max) {
            max = num;
        }
    }
}
```
Т.к. числа перебираются в порядке возрастания, то проверку `if (num > max) { ...` (для нахождения максимального значения) можно не выполнять:
```java
for (int num = 1033; num <= 7737; num++) {
    if (check(num)) {
        count++;       
        max = num;
    }
}
```
**Шаг 4.** После того как все значения будут найдены можно вывести ответ:
```java
System.out.println(count + " " + max);
```

Полный код решения доступен [по ссылке](https://github.com/mskorotkov/kege4.doc-java/blob/master/Solutions/Example1_3.java).
