**API НА ВЕРХНЕМ УРОВНЕ**

Класс `Robot` является классом верхнего уровня и описывает полную конфигурацию робота. Каждый объект класса Robot состоит из шасси (объект класса `Chassis`) и набора устройств (массив указателей `devices`), каждое из которых реализует виртуальный класс `Device`.

```C++
class Robot {
public:
   Robot(byte *PWM_pins, byte *DIR_pins);
#if defined(ENCODERS_ON)
   Robot(byte *PWM_pins, byte *DIR_pins, byte *ENCODER_pins);
#endif  // ENCODERS_ON
   ~Robot();
   Chassis chassis;
   void Sync();
   
   /*подключение устройства к роботу*/
   int attachDevice(Device *dev);
   int dettachDevice(Device *dev);
   int dettachDevice(byte DeviceIndex);
   
   Device* getDeviceByIndex(byte DeviceIndex);
   byte getDeviceCount();
	
protected:
   Device* _devices[ROBOT_MAX_DEVICES];
   byte _device_count;
};
``` 
В конструкторе выполняется первоначальная настройка шасси и начальных значений конфигурации робота. 

Метод `Sync()` реализует необходимые операции для шасси и для всех подключенных к роботу устройств каждый шаг основного цикла `loop()` скетча ARDUINO.
Методы `Sync()` класса Robot внутри себя вызывают соответствующие методы `Sync()` шасси и всех подключенных к роботу устройств.