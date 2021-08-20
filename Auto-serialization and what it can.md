ElegantNetworking генерирует логику сериализации ваших структур данных в последовательность байт.
Это довольно мощная фича и, помимо подготовки данных для передачи по сети,
может использовать для других целей, например, сохранения данных на диск(ссылка)

Логика сериализации генерируется для элегантных пакетов,
реализующих интерфейсы пакетов и помеченных аннотаций @ElegantPacket
а также классов, реализующих IByteBufSerializable и помеченных аннотацией @ElegantSerializable.
```java
@ElegantPacket
public class SomePacket implements ClientToServerPacket {
    ...
}

@ElegantSerializable
public class SomeData implements IByteBufSerializable {
    ...
}
```
## Using generated serializers for custom purpose
Чтобы получить объект сериализатора для вашего класса:
```java
ISerializerBase<SomeData> serializer = ElegantNetworking.getByteBufSerializerFor(SomeData.class);

NbtSerializer<SomeData> nbtSerializer = ElegantNetworking.getNbtSerializerFor(SomeData.class);
```
Вам скорее всего не понадобится использовать `getByteBufSerializerFor`,
однако `getNbtSerializerFor` может быть весьма полезным:
```java
SomeData data = new SomeData(...);
NBTTagCompound nbt = nbtSerializer.serialize(data);
SomeData readedData = nbtSerializer.unserialize(nbt);
assert(data.equals(readedData)); // deserialized value will be same
```

## Какие классы могут быть авто-сериализуемыми
В основном, все, для чего можно вручную написать логику сериализации,
также может быть автосериализуемым.
### Дата-классы
Типичный дата-класс состоит из полей, геттеров, сеттеров и конструкторов. 
ElegantNetworking накладывает некоторые дополнительные требования:
+ Наличие конструктора для всех финальных полей
  + Если финальных полей нет - то конструктор без аргументов
  + Порядок аргументов должен сопадать с порядком объявления полей
  ```java
  @ElegantPacket
  public class SomePacket implements ClientToServerPacket{
    final int a;
    final double b;
    String c;
    
    public SomePacket(int a, int b){
      this.a = a;
      this.b = b;
    }
  }
  ```
+ Все поля должны быть доступны в пределах package
  ```java
  @ElegantPacket
  public class SomePacket implements ClientToServerPacket{
    int a; //accessible from package itself
    double b; //accessible from package itself
    private String c; //accessible from package by getter and setter
  
    public String getC(){
      return c;
    }
  
    public void setC(String c) {
      this.c = c;
    }   
  }
  ```
+ Типы полей долнжы быть сериализуемыми
  + Таким образом требования применяются рекурсивно

Если какое-то поле не требуетстя сериализовать, то его стоит пометить модификатором `transient`
```java
@ElegantPacket
public class SomePacket implements ClientToServerPacket {
  int a; //serializable
  transient double b; //not serializable
}
```
### Коллекции
Поддерживаются все стандартные коллекции и часто используемые коллекции из доступных в Forge библиотек.

Тип элементов коллекции должен быть сериализуемым.

Кастомные коллекции пока не поддерживаются.
### Абстрактные классы, интерфейсы и нефинальные классы
Классы, имеющие больше одной реализации могут быть использованы 
в качестве эквивалента [алгебраической суммы](https://en.wikipedia.org/wiki/Algebraic_data_type).
```java
public interface Tree<A> {
}

public class Empty<A> implements Tree<A>{
}

public class Node<A> implements Tree<A>{
    final A value;
    final Node<A> left;
    final Node<A> right;
    
    //constructor, etc
    ...
}
```
Каждый абстрактный класс или интерфейс должен иметь хотя бы одну не абстрактную реализацию
### Регистрируемые объекты
Forge предоставляет механизм для учета 
различных игровых объектов - предметов, блоков, жидкостей и прочих.
ElegantNetworking умеет сериализовывать такие объекты. 
Конктеный список зависит от версии игры и его можно посмотреть в классе
`hohserg.elegant.networking.impl.RegistrableSingletonSerializer.RegistryHandler`:
+ [1.7.10](https://github.com/ElegantNetworking/ElegantNetworking_1.7.10/blob/master/src/main/java/hohserg/elegant/networking/impl/RegistrableSingletonSerializer.java#L72-L86)
+ [1.12](https://github.com/ElegantNetworking/ElegantNetworking_1.12/blob/master/src/main/java/hohserg/elegant/networking/impl/RegistrableSingletonSerializer.java)
+ [1.16](https://github.com/ElegantNetworking/ElegantNetworking_1.16/blob/master/src/main/java/hohserg/elegant/networking/impl/RegistrableSingletonSerializer.java)

Пример:
```java
@ElegantPacket
public class SomePacket implements ClientToServerPacket {
  Item someItem;
  Block someBlock;
  Fluid someFluid;
}
```

### Прочие сериализуемые типы
Примитивы, массивы, енумы, ItemStack, BlockPos, NBT тэги, ResourceLocation, UUID - эти типы просто поддерживаются


## Переопределение сериализации
Иногда вы можете захотеть написать собственную логику сериализации.

Для этого:
1. Реализуйте в вашем классе `IByteBufSerializable`
2. Переопределите метод `serialize`
   + он должен записать байтовое представление вашего класса в ByteBuf аргумент
3. Создайте конструктор, принимающий ByteBuf
   + он должен заполнить прочитать данные из ByteBuf аргумента и заполнить ими поля класса
## Часто возникающие ошибки
