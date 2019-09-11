# ИТ Кариера
Електронно хранилище с учебни материали по националната програма "Обучение за ИТ кариера" на Министерството на образованието и науката (МОН) за придобиване на професия "Приложен програмист". 

Повече информация за програмата на електронния портал: https://it-kariera.mon.bg/e-learning/, както и на страницата на Фондация "Софтуерен университет": http://softuni.foundation/projects/applied-software-developer-profession/

# Модул 1. Увод в програмирането
- Първи стъпки в програмирането
- Пресмятания, оператори, изрази
- Проверки (условни конструкции)
- Повторения (цикли)
- Подпрограми (функции и методи)
- Практически изпит

# Модул 2. Програмиране
- Сорс-контрол системи
- Бройни системи
- Типове данни
- Масиви и списъци
- Дебъгване и работа с дебъгер
- Стрингове и работа с текст
- Многомерни масиви
- Речници и хеш-таблици

## Системи за контрол на версиите

1. Изтеглете и инсталирайте програмата:
https://git-scm.com/download/win

2. Стартирайте командния ред.

3. Клонирайте отдалеченото в локално хранилище:
```
git clone https://github.com/dimitarminchev/ITCareer
```
4. Направете промени в локалното хранилище.

5. Проверка на промените в локалното хранилище:
```
git status
```
6. Изтегляне и сливане на промени от отдалеченото в локалното хранилище:
```
git pull
```
7. Подготовка на всички файлове за добавяне към отдалеченото хранилище:
```
git add .
```
8. Предаване от локалното хранилище:
```
git commit -m "Update"
```
9. Изпращане на промените към отдалеченото хранилище:
```
git push
```

## Типове данни

### Цели типове
| Тип    | Бита | Обхват                                                   |
| ------ | ---- | -------------------------------------------------------- |
| sbyte  | 8    | -128 ... 127                                             |
| byte   | 8    | 0 ... 255                                                |
| short  | 16   | -32 768 ... 32 767                                       |
| ushort | 16   | 0 ... 65 535                                             |
| int    | 32   | -2 147 483 648 ... 2 147 483 647                         |
| uint   | 32   | 0... 4 294 967 295                                       |
| long   | 64   | -9 223 372 036 854 775 808 ... 9 223 372 036 854 775 807 |
| ulong  | 64   | 0 ... 18 446 744 073 709 551 615                         |

### Реални типове
| Тип     | Бита | Обхват                         |
| ------- | ---- | ------------------------------ |
| float   | 32   | 1.5 × 10^−45  ... 3.4 × 10^38  |
| double  | 64   | 5.0 × 10^−324 ... 1.7 × 10^308 |
| decimal | 128  | 1,0 × 10^-28  ... 7,9 × 10^28  |

## Списъци

### Създаване на списък
```
List<string> list = new List<string>() { "one", "two", "three", "four", "five", "six"};
```

### Въвеждане на списък в конзолата
```
List<int> list = Console.ReadLine().Split().Select(int.Parse).ToList();
```

### Отпечатване на списък в конзолата
```
Console.WriteLine(string.Join(", ", list));   
```

### Операции със списъци

| Операция               | Информация                                               |
| ---------------------- | -------------------------------------------------------- |
| Add(element)           | добавя елемент към List<T>                               |
| Count                  | връща броя на елементите в List<T>                       |
| Remove(element)        | премахва първото срещане на елемент (връща true / false) |
| RemoveAt(index)        | премахва елемент по неговия индекс                       |
| Insert(index, element) | вмъква елемент на зададената позиция                     |
| Contains(element)      | определя дали елемента се съдържа в списъка              |
| Sort()                 | сортира във възходящ ред                                 |
| Reverse()              | обръща списъка наобратно                                 |

## Символни низове

### String and Char Array
```
string str = new String(new char[] {'s', 't', 'r'});
char[] array = str.ToCharArray(); // ['s', 't', 'r']
```

### Compare
```
int result = string.Compare(str1, str2);
// result == 0 if str1 equals str2
// result < 0 if str1 is before str2
// result > 0 if str1 is after str2
```

### Concat
```
string str = string.Concat(str1, str2); 
```

### IndexOf
```
string email = "vasko@gmail.org";
int index = email.IndexOf("@"); // 5
```

### LastIndexOf
```
string verse = "To be or not to be...";
int index = verse.LastIndexOf("be"); // 16
```

### Substring
```
string filename = @"C:\Pics\Rila2017.jpg";
string name = filename.Substring(8, 8); // "Rila2017"
```

### Split
```
string listOfBeers = "Amstel, Zagorka, Tuborg, Becks.";
string[] beers = listOfBeers.Split(' ', ',', '.');
```

### Replace
```
string cocktail = "Vodka + Martini + Cherry";
string replaced = cocktail.Replace("+", "and"); // Vodka and Martini and Cherry
```

### Remove
```
string price = "$ 1234567";
string lowPrice = price.Remove(2, 3); // $ 4567
```

### ToLower and ToUpper
```
string alpha = "aBcDeFg";
string lowerAlpha = alpha.ToLower(); // abcdefg
string upperAlpha = alpha.ToUpper(); // ABCDEFG
```

### Trim, TrimStart and TrimEnd
```
string s = "    example of white space    ";
string clean = s.Trim(); // "example of white space"
string left = s.TrimStart(); // "example of white space    "  
string right = s.TrimEnd(); // "    example of white space" 
```

### StringBuilder
```
var builder = new StringBuilder(100);
builder.Append("Hello Maria, how are you?");
Console.WriteLine(builder); // Hello Maria, how are you?
builder[6] = 'D';
Console.WriteLine(builder); // Hello Daria, how are you?
builder.Remove(5, 6);
Console.WriteLine(builder); // Hello, how are you?
builder.Insert(5, " Peter");
Console.WriteLine(builder); // Hello Peter, how are you?
builder.Replace("Peter", "George");
Console.WriteLine(builder); // Hello George, how are you?
string text = builder.ToString();
```

## Речници и хеш таблици

### Речници и сортирани речници
Dictionary
```
var dict = new Dictionary<string, int>();
foreach (var pair in dict) 
Console.WriteLine("{0} -> {1}", pair.Key, pair.Value);
```
SortedDictionary
```
var sortedDict = new SortedDictionary<string,int>();
Console.WriteLine(String.Join(", ", sortedDict.Keys));
Console.WriteLine(String.Join(", ", sortedDict.Values));
```
Функции
- Count = пази броя на двойките от ключ-стойност
- Keys = съдържа уникалните ключове 
- Values = съдържа всички стойности
- Основни операции: [], Add(), Remove(), Clear()
- ContainsKey() = проверява дали даден ключ съществува в речника (бърза операция)
- ContainsValue() = проверява дали дадена стойност съществува в речника (бавна операция)
- TryGetValue() = проверява дали даден ключ съществува в речника и отпечатва стойността му

### LINQ 
- Min() = намира най-малкия елемент в колекция
- Max() = намира най-големия елемент в колекция
- Sum() = намира сумата на всички елементи в колекция
- Average() = намира средноаритметичното на всички елементи
- Select() = въвежда колекция на един ред
- ToArray() и ToList() = преобразуване на колекции
- OrderBy(), OrderByDescending() и ThenBy() = сортиране на колекции
- Take() = взимане на определени елементи
- Skip() = пропускане на елементи

### Ламбда изрази
Филтриране на колекции чрез Where() и Count()
```
int[] nums = { 1, 2, 3, 4, 5, 6};
nums = nums.Where(num => num % 2 == 0).ToArray(); // nums = [2, 4, 6]
int count = nums.Count(num => num % 2 == 0); // count = 3
```
Филтриране и сортиране с Ламбда функции
```
int[] nums = { 11, 99, 33, 55, 77, 44, 66, 22, 88 };
nums.OrderBy(x => x).Take(3);    // 11 22 33
nums.Where(x => x < 50);         // 11 33 44 22
nums.Count(x => x % 2 == 1);     // 5
nums.Select(x => x * 2).Take(5); // 22 198 66 110 154
```
Извличане на уникални елементи от колекция
```
int[] nums = { 1, 2, 2, 3, 4, 5, 6, -2, 2, 0, 15, 3, 1, 0, 6 };
nums = nums.Distinct().ToArray(); // nums = [1, 2, 3, 4, 5, 6, -2, 0, 15]
```
Извличане на един елемент от колекция
```
int[] nums = { 1, 2, 3, 4, 5, 6 };
int firstNum = nums.First(x => x % 2 == 0); // 1
int lastNum = nums.Last(x => x % 2 == 1); // 6
int singleNum = nums.Single(x => x == 4); // 4
```
Обръщане и слепяне на колекции
```
int[] nums = { 1, 2, 3, 4, 5, 6};
nums = nums.Reverse(); // nums = 6, 5, 4, 3, 2, 1
int[] otherNums = { 7, 8, 9, 0 };
nums = nums.Concat(otherNums); // nums = 1, 2, 3, 4, 5, 6, 7, 8, 9, 0
```

# Модул 3. Увод в обектно-ориентирано програмиране
- Дефиниране на класове
- Полета и методи
- Енкапсулация на данни
- Статични полета и методи

# Модул 4. Увод в Алгоритмите и структурите от данни
- Въведение в алгоритмите
- Линейни структури от данни
- Алгоритми върху линейни структури
- Алгоритми за сортиране
- Алгоритми за търсене

### Data Structures 
- ArrayList = Разтеглив масив
- DynamicList = Свързан списък
- CircularQueue = Кръгова опашка
- ArrayStack = Статичен стек
- ReversedList = Обратен списък
- DoublyLinkedList = Двусвързан спиък
- LinkedQueue = Свързана опашка
- LinkedStack = Свързан стек

### Sorting 
- FisherYatesShuffle = Разбърване = О(N)
- SelectionSort = Сортиране чрез пряка селекция = О(N^2)
- BubbleSort = Сортиране по метода на мехурчето = О(N^2)
- InsertionSort = Сортиране чрез вмъкване = О(N^2)
- MergeSort = Сортиране чрез сливане = O(N*log(N))
- QuickSort = Бързо сортиране = O(N*log(N))

### Searching 
- LinearSearch = Линейно търсене = O(n)
- RecursiveBinarySearch = Рекурсивно двоично търсене = O(log(N))
- BinarySearch = Двоично търсене = O(log(n))
- InterpolationSearch = Интерполационно търсене = O(log(log(N))
- EasySearch = Лесно търсене = O(N)

# Модул 5. Обектно-ориентирано програмиране
- Компонентно тестване
- Дефиниране на класове за напреднали
- Шаблонни класове
- Наследяване, абстракция, интерфейси
- Полиморфизъм в ООП
- Работа с обекти
- Елементи от функционалното програмиране
- Комуникация между обекти (събития / интерфейси)
- Изключения (exceptions)
- Работа с потоци и файлове
- Базови шаблони за дизайн (design patterns)

# Модул 6. Бази данни
- Въведение в базите данни
- Моделиране на релационни бази от данни
- Заявки за извличане и промяна на данни
- Сложни заявки за извличане на данни Съединения на таблици (SQL JOIN)
- Агрегация и групиране на данни
- Скаларни функции, работа с дати, транзакции

# Модул 7. Разработка на софтуер
- Увод в разработката на софтуер. Преглед на трислойния модел
- Увод в концепцията за тестване. Писане на unit тестове
- Увод в концепцията за дебъгване. Откриване и отстраняване на проблеми
- Преработка и постепенни промени
- Инструменти за разработка
- Пакети и външни библиотеки
- Свързване на приложения с бази от данни
- Създаване на приложения с няколко потребителски интерфейса

# Модул 8. Въведение в операционни системи и вградени системи

## Част I. Операционни системи
- Структура на компютърните системи
- Структура на операционните системи
- Въведение в Linux ОС
- Основни Linux команди

## Част II. Вграденисистеми
- Увод във вградените системи
- Основи на електрониката елементи 
- Регистрация в емулатора
- Запознаване с ардуино и емулатора
- ШИМ 
- Потенциометри
- Сензори 
- Управление на DC мотори
- Управление на сервомотори
- Колесна платформа с Bluetooth управление
- Колесна платформа с IR управление

# Модул 9. Алгоритми и структури от данни
- Greedy algorithms
- Recursion and backtracking
- Combinatorics
- Dynamic programming
- Trees
- Hashing and hash tables
- Graphs and graph algorithms