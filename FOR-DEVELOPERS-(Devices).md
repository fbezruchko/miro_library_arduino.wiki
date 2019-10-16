**ПРОГРАММНАЯ МОДЕЛЬ УСТРОЙСТВ**

В программной модели робота MIRO все, что подключено к плате ARDUINO, помимо основного движетельного комплекса и датчиков одометрии, считается "устройством". К роботу могут быть подключены различные устройства - датчики, исполнительные механизмы, элементы индикации и пр. Рассмотрим на примере простого устройства (элемента светодиодной подсветки робота) программную модель устройств, подключаемых к роботу.

Класс `MIROLed` описывает одно из устройств светодиодной подсветки робота:
```C++
class MIROLed : virtual public Device {
public:
	void SetParam(byte bnum, byte *pvalue);
        void GetParam(byte bnum, byte *pvalue);
	
	byte GetPinsCount();
	char* GetName();
	byte GetParamCount();
	
	void Init(byte pin);
	void On(byte value);
	void On();
	void Off();
private:
    byte value;
};
```
Класс `Device` хранит параметры о подключении устройства и имеет единственный виртуальный метод `Sync()`:

```C++
class Device
{
public:
	virtual void Sync();
	virtual void SetParam(byte pnum, byte *pvalue);
        virtual void GetParam(byte pnum, byte *pvalue);
	virtual byte GetPinsCount();
	virtual char* GetName();
	virtual byte GetParamCount();

protected:	
	byte *pins[2]; //Массив пинов. Первый байт определяет номер пина, второй - тип (INPUT/OUTPUT)
};
```
Как можно заметить, класс `MIROLed` не содержит реализации метода `Sync()` - для этого устройства не нужно выполнять какие-либо операции на каждом шаге цикла `loop()`. Однако, классы других устройств могут содержать реализацию этого метода.

Метод `Init()` класса `Led` настраивает пины платы ARDUINO для устройства:

```C++
#define NUM 0
#define TYPE 1

void MIROLed::Init(byte pin)
{
	this->pins[NUM] = malloc(LED_PINS_COUNT);
	this->pins[TYPE] = malloc(LED_PINS_COUNT);
	this->pins[NUM][0] = pin;
	this->pins[TYPE][0] = OUTPUT;
	pinMode(pin, OUTPUT);
}
```

Метод `Init()` каждого устройства должны вызываться отдельно в функции `setup()` скетча ARDUINO. Это может показаться не очень удобным, тем не менее, такое решение позволяет разработчикам легко интегрировать в API свое устройство, просто добавляя в библиотеку файлы, содержащие реализацию класса устройства. В отличие от метода `Sync()`, для инициализации устройств методом `Init()` может потребоваться передача в него различных параметров.

Методы `GetParam()` и `SetParam()` служат для получения и установки значений параметра устройства. У каждого устройства может быть свой набор параметров.

Метод `GetParamCount()` возвращает число параметров, поддерживаемых устройством.

Метод `GetName()` возвращает сокращенное имя типа устройства. Например, для устройства класса MIROLed этот метод вернет "LED". Эта строка определена в файле реализации класса MIROLed.cpp:

```C++
const char _const_dev_name[] = "LED";
```