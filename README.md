# practice4
Рекурсия и исключения в Java

Данный репозиторий содержит решение практической работы № 4. В ходе работы освоены разработка рекурсивных алгоритмов на языке Java (базовый случай, шаг рекурсии, сведение задачи к подзадачам, решение без циклов, строк и массивов) и работа с исключениями: применение try/catch/finally, генерация исключений throw/throws, иерархия классов исключений от java.lang.Throwable, обработка ошибок ввода и деления.

Вариант — № 3 (номер в журнале группы): в части 1 выполнены задания с 3 по 5; в части 2 выполнены все 8 заданий. Всего — 11 заданий.

Структура проекта

Код разделён на независимые директории, соответствующие частям практики:

part1 — Рекурсия (ПР № 8): задания 3–5 варианта № 3, классы Task3, Task4, Task5.
part2 — Исключения и работа с ними в Java (ПР № 18): задания 1–8, классы Exception1, Exception2, Exception3, Exception4, ThrowsDemo, ThrowsDemo6, ThrowsDemo7, Exception8.
Содержание выполненных работ
Практическая работа № 4. Рекурсия и исключения в Java

Цель: разработка и программирование рекурсивных алгоритмов на языке Java; освоение механизмов обработки исключений — try, catch, finally, throw, throws — и иерархии классов исключений.

Часть 1. Рекурсия (вариант № 3)

Задание 3. От A до B. Даны два целых числа A и B (каждое в отдельной строке). Программа выводит все числа от A до B включительно: в порядке возрастания, если A < B, в порядке убывания в противном случае. Реализация — один цикл for с условием направления: if (a <= b) — перебор с i++, иначе перебор с i--. Класс Task3, ввод через Scanner.

Задание 4. Заданная сумма цифр. Даны натуральные числа k и s. Определено количество k-значных натуральных чисел без ведущего нуля, сумма цифр которых равна s. Рекурсивный метод count(pos, sumLeft, started): на первой позиции цифра от 1 до 9, далее от 0 до 9; отсечение if (d > sumLeft) break; базовый случай — pos == k и sumLeft == 0, тогда возвращается 1, иначе 0. Класс Task4.

Задание 5. Сумма цифр числа. Дано натуральное число N. Вычислена сумма его цифр. При решении не использованы строки, списки, массивы и циклы — только рекурсия и целочисленная арифметика: n % 10 + sumDigits(n / 10), базовый случай n == 0 возвращает 0. Класс Task5.

Часть 2. Исключения и работа с ними в Java (все задания)

Задание 1. ArithmeticException. Класс Exception1, метод exceptionDemo(). В try выполняется System.out.println(2 / 0); catch (ArithmeticException e) выводит "Attempted division by zero". Деление на ноль — ArithmeticException, наследник RuntimeException, поэтому блок catch (Exception e) тоже его перехватывает (показано в задании 4).

Задание 2. NumberFormatException. Класс Exception2. Scanner читает строку, Integer.parseInt() разбирает её в число, выводится 2 / i. Два catch-блока: NumberFormatException ("Not a valid integer") и ArithmeticException ("Division by zero"). Неверный ввод отклоняется с сообщением об ошибке, а не "исправляется" молча.

Задание 3. Несколько catch-блоков для одного try. Класс Exception3. Один try с выходом за границы массива (arr[10] = 1 → ArrayIndexOutOfBoundsException); три catch от частного к общему: ArrayIndexOutOfBoundsException → RuntimeException → Exception. Порядок блоков обязателен: более общий блок раньше ставить нельзя — код не скомпилируется.

Задание 4. finally — выполняется всегда. Класс Exception4. В try после вывода выполняется throw new RuntimeException(); catch (Exception e) ловит его и выводит имя класса; finally выводит сообщение в любом случае — даже когда в try произошло исключение. Подтверждено правило: finally выполняется всегда, в том числе при throw и return.

Задание 5. throw / throws — NullPointerException. Класс ThrowsDemo. Метод getDetails(String key) при key == null делает throw new NullPointerException("null key in getDetails"). В main исключение перехватывается, выводится e.getMessage(). Показана разница: throw — генерация исключения в точке кода, throws — объявление в сигнатуре метода.

Задание 6. Стек-трейс при необработанном исключении. Класс ThrowsDemo6. Метод getDetails без try-catch пробрасывает NullPointerException до main; JVM печатает стек-трейс: java.lang.NullPointerException: null key in getDetails с трассой вызовов (getDetails → printMessage → main). Неперехваченное исключение завершает программу с диагностикой.

Задание 7. Проброс исключения через catch → throw. Класс ThrowsDemo7. getKey() читает строку из Scanner и вызывает printDetails(key); printDetails ловит Exception и делает throw e; getDetails объявляет throws Exception и бросает его при пустой строке ("Key set to empty string"). В main исключение ловится и выводится сообщение. Показано: catch может не гасить исключение, а перебрасывать его дальше; вызывающая сторона обязана обработать или объявить проверяемое исключение.

Задание 8. try-catch-finally + управление потоком (break / continue / return). Класс Exception8. В цикле for по i от 0 до 4: при i == 2 — throw new IllegalArgumentException("i==2 not allowed"), перехват в catch с continue; finally выводит сообщение на каждой итерации, включая итерацию с continue; при i == 3 — break. По завершении выводится "Done". Подтверждено: finally выполняется даже при continue и break, а return внутри try не пропускает finally.

Использованные классы и методы
Часть 1 (рекурсия)
рекурсивные методы: базовый случай (условие остановки) + шаг рекурсии (сведение задачи к подзадаче);
Scanner — ввод чисел (nextInt());
целочисленная арифметика для цифр: n % 10, n / 10;
System.out.print / println — вывод.
Часть 2 (исключения)
try / catch / finally — охраняемый блок, перехват по типу исключения, гарантированно выполняемый финальный блок;
throw new RuntimeException() / NullPointerException() / IllegalArgumentException() — генерация исключения в точке кода;
throws Exception в сигнатуре метода — объявление проверяемого исключения, обязанность вызывающей стороны обработать или перебросить;
иерархия исключений от java.lang.Throwable (наследник java.lang.Object, а не наоборот): Throwable → Exception → RuntimeException (ArithmeticException, NullPointerException, NumberFormatException, ArrayIndexOutOfBoundsException, IllegalArgumentException) и Throwable → Error (OutOfMemoryError, StackOverflowError, ThreadDeath); catch (Exception e) не перехватывает Error;
Scanner, Integer.parseInt() — ввод строки и разбор её в число (источник NumberFormatException);
e.getMessage(), e.getClass().getSimpleName() — вывод сообщения и имени класса исключения.
