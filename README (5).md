# Лабораторна робота №5 (Варіант 6)

Студент: Воробій В. А.  
Група: ІСТ-21/1

---

## Завдання (Варіант 6)

Створити абстрактний БАЗОВИЙ клас з віртуальною функцією – сума прогресії. Створити похідні класи: АРИФМЕТИЧНА ПРОГРЕСІЯ та ГЕОМЕТРИЧНА ПРОГРЕСІЯ. Кожний клас має два поля типу double. Перше – перший елемент прогресії, друге – постійна різниця для арифметичної і постійне відношення для геометричної прогресії. Визначити функцію обчислення суми, де параметром є кількість елементів прогресії.

```cpp
#include <iostream>
#include <cmath>
#include <windows.h>

using namespace std;

// абстрактний базовий клас
class Progression
{
protected:
    double first;   // перший елемент a0
    double step;    // різниця d або відношення r

public:
    Progression(double a0, double s) : first(a0), step(s) {}
    virtual ~Progression() {}

    virtual double element(int j) const = 0;
    virtual double sum(int n) const = 0;   // n - кількість елементів
    virtual const char* name() const = 0;

    void show(int n) const
    {
        cout << name() << " прогресія: ";
        for (int j = 0; j < n; j++)
            cout << element(j) << " ";
        cout << endl;
        cout << "Сума " << n << " елементів = " << sum(n) << endl;
    }
};

class Arithmetic : public Progression
{
public:
    Arithmetic(double a0, double d) : Progression(a0, d) {}

    double element(int j) const override { return first + j * step; }

    double sum(int n) const override
    {
        return n * (first + element(n - 1)) / 2.0;
    }

    const char* name() const override { return "Арифметична"; }
};

class Geometric : public Progression
{
public:
    Geometric(double a0, double r) : Progression(a0, r) {}

    double element(int j) const override { return first * pow(step, j); }

    double sum(int n) const override
    {
        if (step == 1.0) return n * first;
        return (first - element(n - 1) * step) / (1.0 - step);
    }

    const char* name() const override { return "Геометрична"; }
};

int main()
{
    SetConsoleOutputCP(1251);
    SetConsoleCP(1251);

    double a0, d, b0, r;
    int n;

    cout << "Арифметична прогресія, введіть a0 та d: ";
    cin >> a0 >> d;
    cout << "Геометрична прогресія, введіть a0 та r: ";
    cin >> b0 >> r;
    cout << "Введіть кількість елементів n: ";
    cin >> n;

    if (!cin || n <= 0)
    {
        cout << "Помилка: некоректні вхідні дані" << endl;
        return 1;
    }

    Arithmetic arithmetic(a0, d);
    Geometric geometric(b0, r);

    // пізнє зв'язування через вказівники на базовий клас
    Progression* items[2] = { &arithmetic, &geometric };

    for (int i = 0; i < 2; i++)
    {
        cout << endl;
        items[i]->show(n);
    }

    return 0;
}
```

Набір даних 1

```text
Арифметична прогресія, введіть a0 та d: 2 3
Геометрична прогресія, введіть a0 та r: 3 2
Введіть кількість елементів n: 5

Арифметична прогресія: 2 5 8 11 14 
Сума 5 елементів = 40

Геометрична прогресія: 3 6 12 24 48 
Сума 5 елементів = 93
```

Набір даних 2

```text
Арифметична прогресія, введіть a0 та d: 10 -2.5
Геометрична прогресія, введіть a0 та r: 100 0.5
Введіть кількість елементів n: 6

Арифметична прогресія: 10 7.5 5 2.5 0 -2.5 
Сума 6 елементів = 22.5

Геометрична прогресія: 100 50 25 12.5 6.25 3.125 
Сума 6 елементів = 196.875
```

Висновки
В ході виконання лабораторної роботи було створено консольну програму C++ з абстрактним класом прогресії та похідними класами арифметичної і геометричної прогресій. Виклик віртуальних функцій через вказівники на базовий клас демонструє поліморфізм (пізнє зв'язування)
