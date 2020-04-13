**ПРОГРАММНАЯ МОДЕЛЬ УСТРОЙСТВ**

В программной модели робота MIRO все, что подключено к плате ARDUINO, помимо основного движительного комплекса и энкодеров, считается "устройством". К роботу могут быть подключены различные устройства - датчики, исполнительные механизмы, элементы индикации и пр. Рассмотрим на примере простого устройства (элемента светодиодной подсветки робота) программную модель устройств, подключаемых к роботу.

Класс `Led` описывает одно из устройств светодиодной подсветки робота:
```C++
class Led : public Device {
public:
	Led(uint8_t* pins, uint8_t pins_count);
	~Led();
	//void Init(uint8_t* pin, uint8_t pin_count = LED_PINS_COUNT);
	char* getName();
	uint8_t getPinsCount();
	uint8_t getParamCount();
	void setParam(uint8_t pnum, uint8_t *pvalue);
        void getParam(uint8_t pnum, uint8_t *pvalue);
private:
        uint8_t _value;
};
```
Виртуальный класс `Device` хранит параметры о подключении устройства и виртуальные методы, используемые как универсальный интерфейс управления любым устройством:

```C++
class Device
{
public:
	Device(uint8_t* pins, uint8_t pins_count);
	~Device();
	virtual char* getName();
	virtual uint8_t getPinsCount();
	virtual uint8_t getParamCount();
	virtual void setParam(uint8_t pnum, uint8_t *pvalue);
        virtual void getParam(uint8_t pnum, uint8_t *pvalue);
	virtual void Sync();
	uint8_t getPinNum(uint8_t pin_num);
	uint8_t getPinType(uint8_t pin_num);

protected:	
	uint8_t *_pins[2]; //Pins array. First int8_t - pin number, second int8_t - type of the pin (INPUT/OUTPUT)
};
```
Как можно заметить, класс `Led` не содержит реализации метода `Sync()` - для этого устройства не нужно выполнять какие-либо операции на каждом шаге цикла `loop()`. Однако, классы других устройств могут содержать реализацию этого метода.

Конструктор класса `Led` настраивает пины платы ARDUINO для устройства:

```C++
#define NUM 0
#define TYPE 1

const char _const_dev_name[] = "LED";
const uint8_t default_pins[] = {13};

Led::Led(uint8_t* pins, uint8_t pins_count = LED_PINS_COUNT) : Device(pins, pins_count)
{
	this->_pins[TYPE][0] = OUTPUT;
	pinMode(this->_pins[NUM][0], OUTPUT);
	this->_value = analogRead(this->_pins[NUM][0]);
}
```

При этом, конструктор класса явно вызывает конструктор родительского класса `Device`.

Методы `getParam()` и `setParam()` служат для получения и установки значений параметра устройства. У каждого устройства может быть свой набор параметров.

Метод `getParamCount()` возвращает число параметров, поддерживаемых устройством.

Метод `getName()` возвращает сокращенное имя типа устройства. Например, для устройства класса Led этот метод вернет "LED". Эта строка определена в файле реализации класса Led.cpp:

```C++
const char _const_dev_name[] = "LED";
```

В программной модели устройств используется патерн проектирования "Фабрика".