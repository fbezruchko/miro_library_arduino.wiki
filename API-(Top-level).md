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

Методы `Sync()` класса Miro внутри себя вызывают соответствующие методы `Sync()` шасси и всех подключенных к роботу устройств.