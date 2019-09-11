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

## Data Structures 
- ArrayList = Разтеглив масив
- DynamicList = Свързан списък
- CircularQueue = Кръгова опашка
- ArrayStack = Статичен стек
- ReversedList = Обратен списък
- DoublyLinkedList = Двусвързан спиък
- LinkedQueue = Свързана опашка
- LinkedStack = Свързан стек

## Sorting 
- FisherYatesShuffle = Разбърване = О(N)
- SelectionSort = Сортиране чрез пряка селекция = О(N^2)
- BubbleSort = Сортиране по метода на мехурчето = О(N^2)
- InsertionSort = Сортиране чрез вмъкване = О(N^2)
- MergeSort = Сортиране чрез сливане = O(N*log(N))
- QuickSort = Бързо сортиране = O(N*log(N))

## Searching 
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

## Unit Testing

Get started with unit testing:
https://docs.microsoft.com/en-us/visualstudio/test/getting-started-with-unit-testing?view=vs-2019

### Visual Studio Team Tests (VSTT)
```
[TestClass] 
public class TheClassName
{
	[TestMethod] 
	public void TheTestName()
	{
		...
```

### AAA = Arrange + Act + Assert
```
[TestMethod] 
public void DespositMoneyTest()
{
	// Arrange
	BankAccount bank = new BankAccount();

	// Act
	bank.Deposit(50);

	// Assert
	Assert.IsTrue(bank.Balance == 50);
}
```

### Atributes
```
[TestClass] = denotes a class holding unit tests
[TestMethod] = denotes a unit test method
[ExpectedException] = test causes an exception
[Timeout] = sets a timeout for test execution
[Ignore] = temporary ignored test case
[ClassInitialize], [ClassCleanup] = setup / cleanup logic for the testing class
[TestInitialize], [TestCleanup] = setup / cleanup logic for each test case
```

### Asserts
```
AreEqual(expected value, calculated value [,message]) = compare two values for equality
AreSame(expected object, current object [,message]) = compare object references
IsNull(object [,message])
IsNotNull(object [,message])
IsTrue(condition)
IsFalse(condition)
Fail(message) = Forced test fail
```

## Зависимости
- Добрa практики за избягване на взаимообвързване на класовете е използването на интерфейсти.
- Интерфейсите са договор, който показва, че дадения клас който наследява интерфейса е задължен да има съответната функционалност.

## Имитиране на обекти 
Userfull Reading:
- [MOQ Quickstart](https://github.com/Moq/moq4/wiki/Quickstart)
- [C# Writing unit tests with NUnit and Moq](https://www.developerhandbook.com/unit-testing/writing-unit-tests-with-nunit-and-moq/)
- [KickStart your Unit Testing using Moq](https://www.codeproject.com/Articles/796014/KickStart-your-Unit-Testing-using-Moq)

## Шаблони
```
class List<T> 
{
    public Add (T element) { ... }
    public T Remove () { ... }
    public T { get; }
}
```

## Интерфейси 
```
interface IBox<T> 
{
    void Add (T element);
    ...
}
class MyList<T> : IBox<T> { ... }
```

## Ограничители 
Ограничаване до референтен тип
```
public void MyMethod<T>() where T : class
```
Ограничаване до примитивен тип
```
public void MyMethod<T>() where T : struct
```
Ограничаване до конструктор
```
public void MyMethod<T>() where T : new ()
```
Ограничаване до статичен базов клас
```
public void MyMethod<T>() where T : BaseClass
```
Ограничаване до шаблонен базов клас
```
public void MyMethod<T,U>() where T : U
```

## Наследяване
Наследяващият клас получава всички членове от родителския си клас.
```
class Person { ... }
class Student : Person { ... }
```
Конструкторите не се наследяват, но може да се използват.
```
public Student(String name, School school) : base(name) { ... }
```
Подкласовете наследават данните с модификатори за достъп (**public**) и  (**protected**), но не и тези с (**private**).
```
this.weight; // Достъп до член от тази инстанция
base.weight; // Достъп до член от базовия клас
```
Виртуалнита методи позволяват пренаписване.
```
public class Animal
{
  public virtual void Eat() { ... }
}
public class Dog : Animal
{   
  public override void Eat() { ... }
}
```

## Абстракция и интерфейси
Абстракцията се постига чрез интерфейси и абстрактни класове и представлява процес на скриване на подробностите на имплементацията и показване само на функционалностите към потребителя.
```
public interface IAnimal {}
public abstract class Mammal {}
public class Person : Mammal, IAnimal {}
```
| Абстрактен клас                                                                                                                                             | Интерфейс                                                                                                                           |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Класът може да наследи само един абстрактен клас.                                                                                                           | Класът може да имплементира няколко интерфейса.                                                                                     |
| Абстрактните класове могат да предоставят целия код и/или само детайлите, които трябва да се презапишат.                                                    | Интерфейсът не може да предоставя никакъв код, предоставя само описание.                                                            |
| Абстрактния клас може да съдържа модификатори за достъп                                                                                                     | Интерфейсите нямат модификатори за достъп. Всичко е публично по подразбиране.                                                       |
| Ако множество имплементации са от сходен вид и имат общо поведение или статут, то абстрактния клас е по-добър избор.                                        | Ако множество имплементации споделят само сигнатурата на методите и нищо друго, то тогава интерфейсът е по-добър избор.             |
| Абстрактният клас може да притежава полета и константи                                                                                                      | Не поддържа полета                                                                                                                  |
| Ако добавим нов метод към абстрактен клас, то имаме опцията да създадем имплементация по подразбиране и така съществуващият код ще може да работи коректно. | Ако добавим нов метод към интерйфес, то трябва да проследим всичките му имплементации и да дефинираме имплементация за новия метод. |

## Презареждане (overloading) 
Методи с едно и също име, но различни сигнатури.
```
public int Add(int a, int b)
public double Add(double a, double b, double c)
public decimal Add(decimal a, decimal b, decimal c)
```

## Презаписване (overriding) 
Създаване на метод със същото име и сигнатура в подклас.
```
public class Person
{
  public virtual string IntroduceYourself() { ... }
}
public class Student : Person
{
  public override string IntroduceYourself() { ... }
}
```

## Итератори

### IEnumerable<T>
Интерфейс за обхождане на колекция
```
public interface IEnumerable<T> : IEnumerable
{
    IEnumerator<T> GetEnumerator();
}
```
### IEnumerator<T>
Предоставя последователно, еднопосочно обхождане на колекция от произволен тип
```
public interface IEnumerator<T> : IEnumerator
{
    bool MoveNext();
    void Reset();
    T Current { get; }
}

public interface IEnumerator
{
    bool MoveNext();
    void Reset();
    object Current { get; }
}
```
- **MoveNext()** = премества итератора към следваща позиция 
- **Reset()** = връща итератора на начална позиция 
- **Current** = връща елемента от колекцията на текущата позиция на итератора

## Компаратори
### IComparable<T>
```
class Point : IComparable<Point>
{
    public int CompareTo(Point otherPoint)
    {
        ...
    }
}
```
### IComparer<T>
```
class CatComparer : IComparer<Cat>
{
    public int Compare(Cat x, Cat y)
    {
        ...
    }
}
```

## Отражение на типове (Reflection)

Техника на програмиране, при която компютърни програми мога да третират други програми като свои данни.

### Type
Основен начин за достъп до метаданните.
```
Type myType = typeof(ClassName);
```
### Name
Предоставя  името на класа.
```
string fullName = typeOf(SomeClass).FullName;
string simpleName = typeOf(SomeClass).Name;
```
### Class and Interface
```
Type baseClassType = testClass.BaseType;
Type[] classInterfaces = testClass.GetInterfaces();
```
### CreateInstance 
Създава екземпляр от класа чрез извикване на конструктора, който най-добре пасва на указаните параметри.
```
Type sbType = Type.GetType("System.Text.StringBuilder");
StringBuilder sbInstance = (StringBuilder) Activator.CreateInstance(sbType);
StringBuilder sbInstCapacity = (StringBuilder)Activator.CreateInstance(sbType, new object[] {10});
```
### Fields
Предоставя публичните полета
```
FieldInfo field = type.GetField("name"); FieldInfo[] publicFields = type.GetFields();
```
Предоставя всички полета
```
FieldInfo[] allFields = type.GetFields(
BindingFlags.Static | BindingFlags.Instance | BindingFlags.Public | BindingFlags.NonPublic); 
```
### Field Type
Получаване на името и типа на полето
```
FieldInfo field = type.GetField("fieldName");
string fieldName = field.Name;
Type fieldType = field.FieldType;
```
### Access Modifiers
```
field.IsPrivate     // частен
field.IsPublic      // публичен
field.IsNonPublic   // не е публичен
field.IsFamily      // защитен (protected)
field.IsAssembly    // вътрешен (internal)
```
### Constructors
```
ConstructorInfo[] publicCtors = type.GetConstructors();
```
### Create New Object Instances
```
StringBuilder builder = (StringBuilder)constructor.Invoke(new object[] params);
```
### Methods
```
MethodInfo[] publicMethods = sbType.GetMethods();
```
Достъп до параметрите на метод и връщания тип данни
```
ParameterInfo[] appendParameters = appendMethod.GetParameters();
Type returnType = appendMethod.ReturnType;
```
Извиква методи
```
appendMethod.Invoke( builder, new object[] { "hi!" });
```

## Функционално програмиране

### Lambda Expressions
```
msg => Console.WriteLine(msg);
(String msg) => { Console.WriteLine(msg); }
() => { Console.WriteLine("hi"); }
(int x, int y) => { return x + y; }
```
### Lambda Functions
| израз         | еквивален                                     |
|---------------|-----------------------------------------------|
| x => x / 2    | static int Func(int x) { return x / 2; }      |
| x => x != 0   | static bool Func(int x) { return x != 0; }    |
| () => 42      | static int Func() { return 42; }              |
| (x, y) => x+y | static int Func(int x, int y) { return x+y; } |

### LINQ & Collcetions
```
ToArray(), ToList()
Select(), Where(), OrderBy()
Min(), Max(), Sum(), Average(), Count()
First(), Last() , Single()
Skip(), Take()
Distinct() 
Reverse()
Concat()
```

## Изключения (Exception)

### Прихващане на изключенията
```
try
{
    ...
}
catch (Exception)
{
    ...
}
finally
{
	...
}
```
**Типове**
- System.ArgumentException
- System.FormatException
- System.NullReferenceException
- System.OutOfMemoryException
- System.StackOverflowException

### Хвърляне на изключения
```
throw new ArgumentException("Invalid amount!");
```
**Типове**
- ArgumentException
- ArgumentNullException 
- ArgumentOutOfRangeException
- NotSupportedException
- NotImplementedException

## Потоци (Streams)
Четене от файл
```
StreamReader reader = new StreamReader("filename.txt");
string line = reader.ReadLine();
```
Запис във файл
```
StreamWriter writer = new StreamWriter("filename.txt");
reader.WriteLine("Hello World");
```

### Стандартни потоци
**File Stream**
```
var fileStream = new FileStream("filename.txt",FileMode.Create);
byte[] bytes = Encoding.UTF8.GetBytes(text);
fileStream.Write(bytes, 0, bytes.Length);
fileStream.Close();
```
**Memory Stream**
```
var memoryStream = new MemoryStream(bytes)
int readByte = memoryStream.ReadByte();
```
**Network Stream**
```
var tcpListener = new TcpListener(IPAddress.Parse("127.0.0.1"), 22);
tcpListener.Start();
NetworkStream stream = tcpListener.AcceptTcpClient().GetStream();

byte[] request = new byte[1024];
stream.Read(request, 0, request.Length);
Console.WriteLine(Encoding.UTF8.GetString(request));

byte[] response = Encoding.UTF8.GetBytes("Hello World");
stream.Write(response, 0, response.Length);
```

# Модул 6. Бази данни
- Въведение в базите данни
- Моделиране на релационни бази от данни
- Заявки за извличане и промяна на данни
- Сложни заявки за извличане на данни Съединения на таблици (SQL JOIN)
- Агрегация и групиране на данни
- Скаларни функции, работа с дати, транзакции

## Въведение 
- MySQL Community Server http://dev.mysql.com/downloads/mysql/
- HeidiSQL http://www.heidisql.com/download.php
```
/* HeidiSQL fix for MySQL Server 8+ (must be Executed in MySQL Workbench) */
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root';
```
### Упражнение
```
/* Създаване на нова база данни */
CREATE SCHEMA minions;

/* Избор на база данни по подразбиране */
USE minions;

/* Създаване на нова таблица */
CREATE TABLE IF NOT EXISTS minions
(
id INT NOT NULL AUTO_INCREMENT,
name VARCHAR(50) NOT NULL,
age INT NULL,
CONSTRAINT pk_minions PRIMARY KEY (id)
);

/* Извеждане на всички записи от таблица  */
SELECT * FROM minions;

/* Добавяне на нови записи в таблица */
INSERT INTO minions (name, age) VALUES ('Kevin', '15');
INSERT INTO minions (name, age) VALUES ('Bob', '22');
INSERT INTO minions (name) VALUES ('Steward');

/* Актуализация на запис от таблица */
UPDATE minions SET age=10 WHERE id=3;

/* Актуализация на всички записи от таблица */
UPDATE minions SET age=age+1;

/* Изтриване на запис от таблица */
DELETE FROM minions WHERE id=2;

/* Изтриване на всички записи от таблица */
DELETE FROM minions;

/* Изтриване на таблица */
DROP TABLE minions;

/* Изтриване на база данни */
DROP SCHEMA minions;
```

## Моделиране на релационни бази от данни
### Връзка: едно към много
```
CREATE TABLE country (
  id INT PRIMARY KEY,
  name TEXT
);
CREATE TABLE city (
  id INT PRIMARY KEY,
  name TEXT,
  country_id INT,
  CONSTRAINT fk_country FOREIGN KEY (id) REFERENCES country(id)
);
```
### Връзка: Много към много
```
CREATE TABLE employees (
  employee_id INT PRIMARY KEY,
  employee_name VARCHAR(50)
);
CREATE TABLE projects (
  project_id INT PRIMARY KEY,
  project_name VARCHAR(50)
);
CREATE TABLE employees_projects (
  employee_id INT,
  project_id INT,
  CONSTRAINT pk_employees_projects PRIMARY KEY(employee_id, project_id),
  CONSTRAINT fk_employees_projects_employees FOREIGN KEY(employee_id) REFERENCES employees(employee_id),
  CONSTRAINT fk_employees_projects_projects FOREIGN KEY(project_id) REFERENCES projects(project_id)
);
```
### Връзка: едно към едно
```
CREATE TABLE drivers (
  driver_id INT PRIMARY KEY,
  driver_name VARCHAR(50)
);
CREATE TABLE cars (
  car_id INT PRIMARY KEY,
  driver_id INT UNIQUE,
  CONSTRAINT fk_cars_drivers FOREIGN KEY (driver_id) REFERENCES drivers(driver_id)
);
```
### Релационна схема  (Entity/Relationship)
![softuni.png](softuni.png)

### Каскадни операции
```
CREATE SCHEMA THES;
USE THES;
CREATE TABLE drivers(
  driver_id INT PRIMARY KEY,
  driver_name VARCHAR(50)
);
CREATE TABLE cars(
  car_id INT PRIMARY KEY,
  driver_id INT,
  CONSTRAINT fk_car_driver FOREIGN KEY(driver_id)
  REFERENCES drivers(driver_id) ON DELETE CASCADE ON UPDATE CASCADE
);
INSERT INTO drivers VALUES (1,'Драган'),(2,'Кънчо'),(3,'Янка');
INSERT INTO cars VALUES (1,1),(2,3),(3,1),(4,2),(5,2),(6,3);

/* Каскадно актуализиране */
UPDATE drivers SET driver_id=42 WHERE driver_id=1;

/* Каскадно изтриеване */
DELETE FROM drivers WHERE driver_id=2;
```

## Съединения на таблици
### JOIN
### INNER JOIN
### OUTER JOIN (LEFT and RIGHT)
### FULL JOIN (LEFT JOIN UNION RIGHT JOIN) and CROSS JOIN

## Агрегация и групиране на данни
```
COUNT, MIN, MAX, SUM, AVG
GROUP BY
HAVING
HAVING
```

## Скаларни функции работа с дати транзакции
```
CREATE PROCEDURE
CREATE FUNCTION
START TRANSACTION + ROLLBACK + COMMIT
CREATE TRIGGER (BEFORE|AFTER + INSERT|UPDATE|DELETE)
```

# Модул 7. Разработка на софтуер
- Увод в разработката на софтуер. Преглед на трислойния модел
- Увод в концепцията за тестване. Писане на unit тестове
- Увод в концепцията за дебъгване. Откриване и отстраняване на проблеми
- Преработка и постепенни промени
- Инструменти за разработка
- Пакети и външни библиотеки
- Свързване на приложения с бази от данни
- Създаване на приложения с няколко потребителски интерфейса

## Компонентнo тестване
Анализ покритието на кода с тестове:
```
Tests > Analize Code Coverage > All Tests
```
Requires: Microsoft Vidual Studio 2017 Enterprise Edition.
![UnitTesting.png](UnitTesting.png)

## Преработка на кода

### Класове и структури
Нотация:
- PascalCase 

Правила:
```
[Съществително] 
[Прилагателно] + [Съществително]
```

Примери:
Student, FileSystem, BinaryTreeNode, Constants, MathUtils, CheckBox, Calendar

### Интерфейси
Правила:
```
'I' + [Глагол] + 'able'
'I' + [Съществително], 'I' + [Прилагателно] + [Съществително]
```
Примери:
- IEnumerable, IFormattable, IDataReader, IList, IHttpModule, ICommandExecutor

### Изброими типове
Правила:
```
[Съществително] 
[Глагол] 
[Прилагателно]
```

Примери:
enum Day { Monday, Tuesday, Wednesday, ... }

### Методи
Нотация:
- PascalCase 

Правила:
```
[Глагол], [Глагол] + [Съществително]
[Глагол] + [Прилагателно] + [Съществително]
```

Примери:
Show, LoadSettingsFile, FindNodeByPattern, ToString, PrintList

### Променливи
Нотация:
- camelCase  

Правила:
```
[Съществително]
[Прилагателно]
[Съществително]
```

Примери:
firstName,  usersList, fontSize, maxSpeed, startIndex, endIndex, charsCount, databaseConnection, createUserSqlCommand

## Integrated Development Environment

| **Кодова дума** | **Действие** |
| --- | --- |
| class | Създава декларация на клас |
| ctor | Създава декларация на конструктор |
| cw | Console.WriteLine(); |
| do | Създава do…while цикъл |
| if | Създава if проверка |
| else | Добавя else към if проверка |
| exception | Създава клас, който наследява от Exception |
| for | for (int i = 0; i \&lt; length; i++) |
| foreach | foreach (var item in collection) |
| forr | for (int i = length - 1; i \&gt;= 0; i--) |
| interface | Създава декларация на интерфейс |
| prop | public int MyProperty { get; set; } |
| propfull | Създава поле + свойство свързано с него |
| switch | Създава switch блок |
| try | Създава try-catch блок |
| while | Създава while цикъл |

## Пакети и външни библиотеки

### JSON.NET
- https://www.newtonsoft.com/json
- http://www.json.org/
- http://json2csharp.com/

** Serialize ** 
```
string json = JsonConvert.SerializeObject(new Product()
{
	Id = 1,
	Name = "Apple",
	Price = 1.2M,
	Stock = 10,
	Expiry = new DateTime(2019,12,31)
});
```

** Deserialize **
```
var client = new WebClient();
var text = client.DownloadString(new Uri("http://api.icndb.com/jokes/random"));
var json = JsonConvert.DeserializeObject<RootObject>(text);
```

## Свързване на приложения с бази от данни

### Part I. Requirements
- [MySQL Connector .NET](https://dev.mysql.com/downloads/connector/net/)
- [MySQL for Visual Studio](https://dev.mysql.com/downloads/windows/visualstudio/)
- [MySQL Sample Employee Database](https://github.com/datacharmer/test_db)
## Part II. MySQL Connection in Visual Studio 2017
```
// Connection String and SQL Query
var connstr = "server=localhost;port=3306;user=root;password=root;database=employees";
var sql = "SELECT dept_name FROM employees.departments;";

// Connection
MySqlConnection connection = new MySqlConnection(connstr);
conn.Open();

// Command
MySqlCommand command = new MySqlCommand(sql, connection);

// Reader
MySqlDataReader reader = command.ExecuteReader();
while (reader.Read()) Console.WriteLine("Name: {0}", reader[0]);

reader.Close();
connection.Close();
```

### part III. Entity Framework and MySQL
NuGet Package Manager Console
```
Install-Package Microsoft.EntityFrameworkCore.Tools
Install-Package MySql.Data.EntityFrameworkCore
Scaffold-DbContext -Connection "server=localhost;port=3306;user=root;password=root;database=employees" -Provider MySql.Data.EntityFrameworkCore -OutputDir Models
```
Program.cs
```
var context = new employeesContext();
{
	// select
	foreach (var department in context.Departments)
	Console.WriteLine(department.DeptName);
}
{
	// update
	var department = context.Departments.FirstOrDefault(d => d.DeptNo == "d002");
	department.DeptName = "Money"; // Finances => Money
	context.SaveChanges();
}
{
	// delete
	var department = context.Departments.FirstOrDefault(d => d.DeptNo == "d002");
	context.Departments.Remove(department);
	context.SaveChanges();
}
```

### part IV. Object Relation Mapping (ORM)
Първи стъпки в ORM технологиите с Entity Framework (Светлин Наков @ БСУ Хакатон 2015)
https://nakov.com/blog/2015/05/29/entity-framework-ef-orm-for-beginners/

Microsoft: [DataBase First](https://docs.microsoft.com/en-us/ef/ef6/modeling/designer/workflows/database-first) vs. [Code First](https://docs.microsoft.com/en-us/ef/ef6/modeling/code-first/workflows/new-database)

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