# Лабораторна робота №4 (Варіант 6)

Студент: Воробій В. А.  
Група: ІСТ-21/1

---

## Завдання (Варіант 6)

За допомогою множинного успадкування визначити клас КОЛО, який вписаний в КВАДРАТ. Класи КОЛО та КВАДРАТ повинні мати методи для обчислення площі та виводу інформації про фігури. Клас КОЛО повинен містити метод для обчислення довжини кола, клас КВАДРАТ – для обчислення периметра квадрата. Інформацію про класи вивести у файл, використовуючи файлові потоки.

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include <iomanip>
#include <windows.h>

using namespace std;

const double PI = 3.14159265358979;

class Circle
{
protected:
    double r;

public:
    Circle(double radius) : r(radius) {}
    ~Circle() {}

    double area() const { return PI * r * r; }
    double length() const { return 2.0 * PI * r; }

    void show(ostream& out) const
    {
        out << "Коло: радіус = " << r << endl;
        out << "  площа = " << area() << endl;
        out << "  довжина кола = " << length() << endl;
    }
};

class Square
{
protected:
    double side;

public:
    Square(double a) : side(a) {}
    ~Square() {}

    double area() const { return side * side; }
    double perimeter() const { return 4.0 * side; }

    void show(ostream& out) const
    {
        out << "Квадрат: сторона = " << side << endl;
        out << "  площа = " << area() << endl;
        out << "  периметр = " << perimeter() << endl;
    }
};

// множинне успадкування: коло, вписане у квадрат
class InscribedCircle : public Circle, public Square
{
public:
    InscribedCircle(double a) : Circle(a / 2.0), Square(a) {}
    ~InscribedCircle() {}

    void show(ostream& out) const
    {
        out << fixed << setprecision(4);
        Square::show(out);
        Circle::show(out);
        out << "Площа квадрата поза колом = "
            << Square::area() - Circle::area() << endl;
    }
};

int main()
{
    SetConsoleOutputCP(1251);
    SetConsoleCP(1251);

    double a;
    cout << "Введіть сторону квадрата: ";
    if (!(cin >> a) || a <= 0)
    {
        cout << "Помилка: сторона має бути додатним числом" << endl;
        return 1;
    }

    InscribedCircle figure(a);

    ofstream fout("result.txt");
    if (!fout)
    {
        cout << "Помилка відкриття файлу для запису" << endl;
        return 1;
    }
    figure.show(fout);
    fout.close();

    ifstream fin("result.txt");
    if (!fin)
    {
        cout << "Помилка відкриття файлу для читання" << endl;
        return 1;
    }

    cout << "Вміст файлу result.txt:" << endl;
    string line;
    while (getline(fin, line))
        cout << line << endl;
    fin.close();

    return 0;
}
```

Набір даних 1

```text
Введіть сторону квадрата: 10
Вміст файлу result.txt:
Квадрат: сторона = 10.0000
  площа = 100.0000
  периметр = 40.0000
Коло: радіус = 5.0000
  площа = 78.5398
  довжина кола = 31.4159
Площа квадрата поза колом = 21.4602
```

Набір даних 2

```text
Введіть сторону квадрата: 4.5
Вміст файлу result.txt:
Квадрат: сторона = 4.5000
  площа = 20.2500
  периметр = 18.0000
Коло: радіус = 2.2500
  площа = 15.9043
  довжина кола = 14.1372
Площа квадрата поза колом = 4.3457
```

Висновки
В ході виконання лабораторної роботи було створено консольну програму C++ з використанням множинного успадкування: клас вписаного кола успадковує класи кола та квадрата. Інформацію про фігури записано у файл і зчитано з нього за допомогою файлових потоків
