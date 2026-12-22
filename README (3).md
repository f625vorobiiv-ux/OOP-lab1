# Лабораторна робота №3 (Варіант 6)

Студент: Воробій В. А.  
Група: ІСТ-21/1

---

## Завдання (Варіант 6)

Створити клас ДІЙСНИХ ЧИСЕЛ. Визначити необхідні конструктори, методи, деструктор. Передбачити в класі методи знаходження найбільшого та найменшого дійсного числа. Перевантажити операцію (+) для додавання чисел, (-) для віднімання, (*) для добутку, (/) для ділення. Перевантажити метод пошуку дійсного числа за такими критеріями: найбільше та найменше число. Передбачити обробку виняткових ситуацій при встановленні та читанні значень полів цього класу.

```cpp
#include <iostream>
#include <string>
#include <stdexcept>
#include <cmath>
#include <windows.h>

using namespace std;

struct Largest {};    // критерій: найбільше число
struct Smallest {};   // критерій: найменше число

class RealNumber
{
private:
    double value;
    bool isSet;

public:
    // конструктори та деструктор
    RealNumber() : value(0.0), isSet(false) {}
    RealNumber(double v) : value(0.0), isSet(false) { set(v); }
    ~RealNumber() {}

    void set(double v)
    {
        if (!isfinite(v))
            throw out_of_range("значення поза допустимими межами");
        value = v;
        isSet = true;
    }

    void set(const string& text)
    {
        size_t pos = 0;
        double v = 0.0;
        try { v = stod(text, &pos); }
        catch (const logic_error&) { pos = 0; }

        if (pos == 0 || pos != text.size())
            throw invalid_argument("\"" + text + "\" не є дійсним числом");
        set(v);
    }

    double get() const
    {
        if (!isSet)
            throw logic_error("значення числа не встановлено");
        return value;
    }

    // перевантаження операцій
    RealNumber operator+(const RealNumber& o) const { return RealNumber(get() + o.get()); }
    RealNumber operator-(const RealNumber& o) const { return RealNumber(get() - o.get()); }
    RealNumber operator*(const RealNumber& o) const { return RealNumber(get() * o.get()); }

    RealNumber operator/(const RealNumber& o) const
    {
        if (o.get() == 0.0)
            throw runtime_error("ділення на нуль");
        return RealNumber(get() / o.get());
    }

    // перевантажений метод пошуку
    static RealNumber find(const RealNumber* arr, int n, Largest)
    {
        if (n <= 0) throw invalid_argument("порожній масив");
        RealNumber result = arr[0];
        for (int i = 1; i < n; i++)
            if (arr[i].get() > result.get()) result = arr[i];
        return result;
    }

    static RealNumber find(const RealNumber* arr, int n, Smallest)
    {
        if (n <= 0) throw invalid_argument("порожній масив");
        RealNumber result = arr[0];
        for (int i = 1; i < n; i++)
            if (arr[i].get() < result.get()) result = arr[i];
        return result;
    }
};

int main()
{
    SetConsoleOutputCP(1251);
    SetConsoleCP(1251);

    const int N = 4;
    RealNumber numbers[N];

    for (int i = 0; i < N; )
    {
        string text;
        cout << "Введіть число " << i + 1 << ": ";
        if (!(cin >> text)) return 1;

        try
        {
            numbers[i].set(text);
            i++;
        }
        catch (const exception& e)
        {
            cout << "Помилка: " << e.what() << endl;
        }
    }

    try
    {
        RealNumber a = numbers[0], b = numbers[1];

        cout << endl;
        cout << "a = " << a.get() << ", b = " << b.get() << endl;
        cout << "a + b = " << (a + b).get() << endl;
        cout << "a - b = " << (a - b).get() << endl;
        cout << "a * b = " << (a * b).get() << endl;
        cout << "Найбільше: " << RealNumber::find(numbers, N, Largest()).get() << endl;
        cout << "Найменше: " << RealNumber::find(numbers, N, Smallest()).get() << endl;
        cout << "a / b = " << (a / b).get() << endl;
    }
    catch (const exception& e)
    {
        cout << "Помилка: " << e.what() << endl;
    }

    return 0;
}
```

Набір даних 1

```text
Введіть число 1: 12.5
Введіть число 2: 4
Введіть число 3: -7.3
Введіть число 4: 20

a = 12.5, b = 4
a + b = 16.5
a - b = 8.5
a * b = 50
Найбільше: 20
Найменше: -7.3
a / b = 3.125
```

Набір даних 2 (з перевіркою виняткових ситуацій)

```text
Введіть число 1: 8
Введіть число 2: abc
Помилка: "abc" не є дійсним числом
Введіть число 2: 0
Введіть число 3: 15.75
Введіть число 4: -2

a = 8, b = 0
a + b = 8
a - b = 8
a * b = 0
Найбільше: 15.75
Найменше: -2
a / b = Помилка: ділення на нуль
```

Висновки
В ході виконання лабораторної роботи було створено консольну програму C++ з класом дійсних чисел, у якому перевантажено конструктори, операції +, -, *, / та метод пошуку, а також реалізовано обробку виняткових ситуацій
