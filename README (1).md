# Лабораторна робота №1 (Варіант 6)

Студент: Воробій В. А.  
Група: ІСТ-21/1

---

## Завдання 1 (Варіант 6)

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
#include <windows.h>

using namespace std;

class ZavdClass
{
private:
    double a, b;

public:
    ZavdClass() : a(0.0), b(0.0) {}

    void Fn_b(double x, double y, double z)
    {
        double arg_atan = (x * x + y) / (z + 1.0);
        double term1 = pow(cos(atan(arg_atan)), 2.0);
        double term2 = (x / z) * exp(3.0 * x + y);

        b = term1 + term2;
    }

    void Fn_a(double x, double y, double z)
    {
        double sin_abs = sin(pow(fabs(x + y), 0.4));
        double num = 1.0 + sqrt(pow(sin_abs, 2.0));

        double sin_cube = sin(pow(y - z, 3.0));
        double den = 2.0 + b * b + pow(sin_cube, 2.0);

        a = num / den + tan(3.0 * x / z);
    }

    double geta() const { return a; }
    double getb() const { return b; }
};

int main()
{
    SetConsoleOutputCP(1251);
    SetConsoleCP(1251);

    const int N = 6;
    double x = 0.48 * N;   // 2.88
    double y = 0.47 * N;   // 2.82
    double z = -1.32 * N;  // -7.92

    ZavdClass zavd;
    zavd.Fn_b(x, y, z);
    zavd.Fn_a(x, y, z);

    cout << fixed << setprecision(4);
    cout << "==========================================" << endl;
    cout << "   РЕЗУЛЬТАТИ ОБЧИСЛЕНЬ (ЗАВДАННЯ 1)" << endl;
    cout << "==========================================" << endl;
    cout << "b = " << zavd.getb() << endl;
    cout << "a = " << zavd.geta() << endl;
    cout << "==========================================" << endl;

    return 0;
}
```

```text
==========================================
   РЕЗУЛЬТАТИ ОБЧИСЛЕНЬ (ЗАВДАННЯ 1)
==========================================
b = -34488.8371
a = -1.9213
==========================================
```

## Завдання 2 (Варіант 6)

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
#include <windows.h>

using namespace std;

class TabulationClass
{
private:
    double y, z;

public:
    TabulationClass(double init_y, double init_z) : y(init_y), z(init_z) {}

    double calc_b(double x) const
    {
        double arg_atan = (x * x + y) / (z + 1.0);
        double term1 = pow(cos(atan(arg_atan)), 2.0);
        double term2 = (x / z) * exp(3.0 * x + y);

        return term1 + term2;
    }

    double calc_a(double x, double b) const
    {
        double sin_abs = sin(pow(fabs(x + y), 0.4));
        double num = 1.0 + sqrt(pow(sin_abs, 2.0));

        double sin_cube = sin(pow(y - z, 3.0));
        double den = 2.0 + b * b + pow(sin_cube, 2.0);

        return num / den + tan(3.0 * x / z);
    }

    void tabulate(double x_start, double x_end, double dx) const
    {
        cout << fixed << setprecision(4);
        cout << "=====================================================" << endl;
        cout << "   ТАБЛИЦЯ ТАБУЛЮВАННЯ ФУНКЦІЙ a(x) ТА b(x)" << endl;
        cout << "=====================================================" << endl;
        cout << "   x      |        b(x)        |        a(x)" << endl;
        cout << "----------+--------------------+---------------------" << endl;

        for (double x = x_start; x <= x_end + 1e-9; x += dx)
        {
            if (fabs(x) < 1e-9) x = 0.0;
            double b_val = calc_b(x);
            double a_val = calc_a(x, b_val);

            cout << setw(8) << x << "  |  "
                 << setw(16) << b_val << "  |  "
                 << setw(16) << a_val << endl;
        }
        cout << "=====================================================" << endl;
    }
};

int main()
{
    SetConsoleOutputCP(1251);
    SetConsoleCP(1251);

    const int N = 6;
    double y = 0.47 * N;   // 2.82
    double z = -1.32 * N;  // -7.92

    TabulationClass tabulator(y, z);
    cout << "Завдання 2 (Табулювання):" << endl;
    tabulator.tabulate(-1.0, 1.0, 0.2);

    return 0;
}
```

```text
=====================================================
   ТАБЛИЦЯ ТАБУЛЮВАННЯ ФУНКЦІЙ a(x) ТА b(x)
=====================================================
   x      |        b(x)        |        a(x)
----------+--------------------+---------------------
 -1.0000  |            0.8719  |            0.9552
 -0.8000  |            0.9537  |            0.8511
 -0.6000  |            1.0357  |            0.7497
 -0.4000  |            1.0988  |            0.6555
 -0.2000  |            1.0866  |            0.5836
  0.0000  |            0.8576  |            0.5736
  0.2000  |            0.0822  |            0.6499
  0.4000  |           -1.9696  |            0.1490
  0.6000  |           -6.8633  |           -0.1912
  0.8000  |          -17.8802  |           -0.3065
  1.0000  |          -41.7805  |           -0.3969
=====================================================
```

Висновки
В ході виконання лабораторної роботи було створено програму C++ з використанням об'єктно-орієнтованого підходу (класів) для обчислення складних математичних виразів за Варіантом №6, а також виконано одновимірне табулювання функцій a і b
