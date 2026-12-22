# Лабораторна робота №2 (Варіант 6)

Студент: Воробій В. А.  
Група: ІСТ-21/1

---

## Завдання (Варіант 6)

Клас ВЕНТИЛЯТОР містить об'єкти класу ДВИГУН, КОНТРОЛЕР, ПУЛЬТ КЕРУВАННЯ. Визначити необхідні дані, конструктори, деструктори та методи роботи з елементами даних. За допомогою пульта керування налаштувати необхідну швидкість обертів двигуна та час відключення вентилятора.

```cpp
#include <iostream>
#include <string>
#include <windows.h>

using namespace std;

class Motor
{
private:
    int speed;   // швидкість: 0 - вимкнено, 1..3
    int rpm;     // оберти за хвилину

public:
    Motor() : speed(0), rpm(0) {}
    ~Motor() {}

    void set(int value)
    {
        speed = value;
        rpm = value * 800;
    }

    int get() const { return speed; }

    void show() const
    {
        cout << "Двигун: швидкість " << speed << ", обертів/хв " << rpm << endl;
    }
};

class Controller
{
private:
    int timer;   // час до відключення, хв

public:
    Controller() : timer(0) {}
    ~Controller() {}

    void set(int minutes) { timer = minutes; }
    int get() const { return timer; }

    void show() const
    {
        cout << "Контролер: відключення через " << timer << " хв" << endl;
    }

    // відлік часу та вимкнення двигуна
    void run(Motor& motor)
    {
        while (timer > 0)
        {
            cout << "  залишилось " << timer << " хв" << endl;
            timer--;
        }
        motor.set(0);
        cout << "Час вийшов, вентилятор вимкнено." << endl;
    }
};

class Remote
{
private:
    string model;

    int readValue(const string& text, int low, int high) const
    {
        int value;
        while (true)
        {
            cout << text;
            if (cin >> value && value >= low && value <= high)
                return value;

            if (cin.eof()) return low;
            cout << endl << "Некоректне значення, повторіть." << endl;
            cin.clear();
            cin.ignore(1000, '\n');
        }
    }

public:
    Remote() : model("RC-6") {}
    ~Remote() {}

    void set(const string& value) { model = value; }
    string get() const { return model; }

    void show() const
    {
        cout << "Пульт керування: " << model << endl;
    }

    void setSpeed(Motor& motor) const
    {
        motor.set(readValue("Введіть швидкість (1-3): ", 1, 3));
    }

    void setTimer(Controller& controller) const
    {
        controller.set(readValue("Введіть час відключення, хв (1-60): ", 1, 60));
    }
};

class Fan
{
private:
    Motor motor;
    Controller controller;
    Remote remote;

public:
    Fan() {}
    ~Fan() {}

    void set()
    {
        remote.setSpeed(motor);
        remote.setTimer(controller);
    }

    bool get() const { return motor.get() > 0; }

    void show() const
    {
        remote.show();
        motor.show();
        controller.show();
        cout << "Стан: " << (get() ? "увімкнено" : "вимкнено") << endl;
    }

    void work()
    {
        controller.run(motor);
    }
};

int main()
{
    SetConsoleOutputCP(1251);
    SetConsoleCP(1251);

    Fan fan;

    fan.set();
    cout << endl;
    fan.show();
    cout << endl;
    fan.work();
    cout << endl;
    fan.show();

    return 0;
}
```

Набір даних 1

```text
Введіть швидкість (1-3): 2
Введіть час відключення, хв (1-60): 3

Пульт керування: RC-6
Двигун: швидкість 2, обертів/хв 1600
Контролер: відключення через 3 хв
Стан: увімкнено

  залишилось 3 хв
  залишилось 2 хв
  залишилось 1 хв
Час вийшов, вентилятор вимкнено.

Пульт керування: RC-6
Двигун: швидкість 0, обертів/хв 0
Контролер: відключення через 0 хв
Стан: вимкнено
```

Набір даних 2

```text
Введіть швидкість (1-3): 3
Введіть час відключення, хв (1-60): 5

Пульт керування: RC-6
Двигун: швидкість 3, обертів/хв 2400
Контролер: відключення через 5 хв
Стан: увімкнено

  залишилось 5 хв
  залишилось 4 хв
  залишилось 3 хв
  залишилось 2 хв
  залишилось 1 хв
Час вийшов, вентилятор вимкнено.

Пульт керування: RC-6
Двигун: швидкість 0, обертів/хв 0
Контролер: відключення через 0 хв
Стан: вимкнено
```

Висновки
В ході виконання лабораторної роботи було створено консольну програму C++ з використанням класів, об'єкти яких входять до складу іншого класу. Клас Fan за допомогою пульта керування налаштовує швидкість двигуна та час відключення вентилятора
