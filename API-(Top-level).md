**API НА ВЕРХНЕМ УРОВНЕ**

Класс `Miro` является классом верхнего уровня и описывает полную конфигурацию робота. Каждый робот MIRO состоит из шасси (объект класса `Chassis`) и набора устройств (массив указателей `devices`), каждое из которых реализует виртуальный класс `Device`.

```C++
class Miro {
public:
	Chassis chassis;
	
	void Init();
	
	void Sync();
...
	int attachDevice(Device *dev);
	int dettachDevice(Device *dev);
	int dettachDevice(byte DeviceIndex);
...
private:
	Device* devices[MAX_DEVICES];
	unsigned int _device_count;
};
``` 
В методе `Init()` выполняется первоначальная настройка шасси и устройств робота. Этот метод обычно следует вызывать в функции `setup()` скетча ARDUINO. 

Метод `Sync()` реализует необходимые операции для шасси и для подключенных к роботу устройств каждый шаг основного цикла `loop()` скетча ARDUINO.

Методы `Init()` и `Sync()` класса Miro внутри себя вызывают соответствующие методы `Init()` и `Sync()` шасси и всех подключенных к роботу устройств.

Рассмотрим пример. Класс `Led` описывает одно из устройств светодиодной подсветки робота:
```C++
class Led : virtual public Device {
public:
	void Init(byte pin);
	void On(byte value);
	void On();
	void Off();
};
```
Класс `Device` хранит параметры и подключении устройства и имеет единственный виртуальный метод `Sync()`:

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
