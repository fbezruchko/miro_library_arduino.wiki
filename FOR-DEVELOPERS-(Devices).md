**ПРОГРАММНАЯ МОДЕЛЬ УСТРОЙСТВ**

В программной модели робота MIRO все, что подключено к плате ARDUINO, помимо основного движительного комплекса и энкодеров, считается "устройством" - все они наследники одного родительского класса `Device`. К роботу могут быть подключены различные устройства - датчики, исполнительные механизмы, элементы индикации и пр. Рассмотрим на примере простого устройства (элемента светодиодной подсветки робота) программную модель устройств, подключаемых к роботу.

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
Абстрактный класс `Device` хранит параметры о подключении устройства и виртуальные методы, используемые как универсальный интерфейс управления любым устройством:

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

**ФАБРИКА УСТРОЙСТВ**
В программной модели устройств используется паттерн проектирования "Фабрика". Понимание того, как все устроено, позволит любому разработчику быстро создать свое устройство для библиотеке MIRO.
1. Итак, каждое устройство должно обладать одной фабричной функциями создания нового объекта класса и одной функцией уничтожения объекта класса. Эти функции не является членами класса устройства, но должны быть объявлены в h-файле устройства. Возможно перегрузка функции создания нового объекта, как будет показано в примере ниже.
2. Функции создания и уничтожения объекта имеет строго определенные имена, список параметров и тип возвращаемого значения. Функция создания имеет имя: "Create" + _const_dev_name[]. Функция уничтожения: "Destoy" + _const_dev_name[]. Функции создания возвращают указатель на созданный ими объект родительского класса `Device`. Например, для устройства Led:
```C++
Device* CreateLED(uint8_t *);
Device* CreateLED();

void DestroyLED(Device*);
```
3. Функция `CreateLED()` (без параметров) создает новое устройство класса Led с назначением пинов по-умолчанию. Функция `CreateLED(uint8_t *)` принимает в качестве параметра массив пинов `uint8_t *_pins[2]`. Функция `DestroyLED(Device*)` уничтожает объект класса по указателю на общий для всех устройств родительский класс `Device`.

4. Реализация этих функций находится в cpp-файле класса устройства:
```C++
Device* CreateLED(uint8_t* pins)
{
	Device* d = new Led(pins);
	return d;
}

Device* CreateLED()
{
	Device* d = new Led((uint8_t*)default_pins);
	return d;
}

void DestroyLED(Device* device)
{
	delete((Led*)device);
	return;
}
```
5. В файле device_types.h содержаться вызовы макросов `NAME_VALUE` для всех устройств в библиотеке для автоматической генерации мега-фабрик по созданию и уничтожению объектов устройств. В качестве параметров в макрос `NAME_VALUE` передаются три значения: имя устройства (LED), количество занимаемых им пинов (1), порядковый номер в этом же списке, начиная с 1. Последним устройством в списке device_types.h должно стоять `NAME_VALUE(NULLDEVICE, 0, 1)` - специальное устройство, помогающее определять границы списков мега-фабрики.

6. Сам макрос NAME_VALUE многократно переопределяется в файле device_types_defines.h. В этом же файле содержаться реализации фабричных функций-заглушек для устройства NULLDEVICE:

```C++
Device* CreateNULLDEVICE(uint8_t* pins)
{
  return nullptr;
}

void DestroyNULLDEVICE(Device* device)
{
  return;
}
```

Для добавления в библиотеку нового устройства (нового класса-наследника от Device) что-либо менять в файле device_types_defines.h не нужно. В этом h-файле происходит множественное переопределение макроса NAME_VALUE с последующим их вызовом для формирования массивов и объединений. Массив указателей на функции `Device* (*DEVICE_CREATOR[NULLDEVICE+1])(uint8_t *)`, к примеру, позволяет по индексу вызывать соответствующую функцию создания нового объекта устройства. А массив указателей `void (*DEVICE_DESTROYER[NULLDEVICE+1])(Device *)` - функцию уничтожения объекта устройства.

7. Класс MIRODevices является мега-фабрикой устройств, представляя собой "обертку" для вызова нужной функции из массивов на указатели функции создания и уничтожения устройств:

```C++
class MIRODevices {
public:

	Device*	CreateDevice(uint8_t id, uint8_t* pins);
	Device* CreateDevice(uint8_t id);
	void DestroyDevice(Device* device);
	
	uint8_t getDeviceId(char* name);
	
	uint8_t getDevicePinsCount(uint8_t id);
	
	char* getDeviceName(uint8_t id);	
};
```

Пример реализации метода `CreateDevice(uint8_t id, uint8_t* pins)` этого класса:
```C++
Device* MIRODevices::CreateDevice(uint8_t id, uint8_t* pins)
{
	return DEVICE_CREATOR[id](pins);
}
```
Таком образом, для динамического (в runtime) создания и уничтожения объектов устройств нужно объявить объект класса `MIRODevices`, а затем, зная id устроства, вызвать метод для его создания/уничтожения:

```C++
MIRODevices devices;
//...
d = devices.CreateDevice(id, pins);
//...
// Use device here
//...
devices.DestroyDevice(d);
```