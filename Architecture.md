Welcome to the miro wiki!

API робота MIRO имеет следующую структуру. Класс `Miro` является классом верхнего уровня и описывает полную конфигурацию робота. Каждый робот MIRO состоит из шасси (объект класса `Chassis`) и набора устройств (Devices), каждое из которых реализует виртуальный класс `Device`. 
Например:

```C++
class Led : virtual public Device {
public:
	void Init(byte pin);
	void On(byte value);
	void On();
	void Off();
};
```
Класс `Led` описывает одно из устройств светодиодной подсветки робота. Класс `Device` хранит параметры и подключении устройства и имеет единственный виртуальный метод `Sync()`:

```C++
class Device
{
public:
	virtual void Sync();
	byte pins_count;
	byte pins[MAX_PINS][2]; // Массив пинов. Первый байт определяет номер пина, второй - тип (INPUT/OUTPUT).
};
```
Метод `Init()` класса `Led` настраивает пины платы ARDUINO для данного устройства:

```C++
#define NUM 0
#define TYPE 1

void Led::Init(byte pin)
{
	this->pins_count = 1;
	this->pins[0][NUM] = pin;
	this->pins[0][TYPE] = OUTPUT;
	pinMode(pin, OUTPUT);
}
```