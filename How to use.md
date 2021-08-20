# Подключение к проекту
Добавьте зависимости в билд-скрипт:
```groovy
dependencies {
    implementation fg.deobf("io.gitlab.hohserg.elegant.networking:elegant-networking-1.12:3.10")
    annotationProcessor "io.gitlab.hohserg.elegant.networking:annotation-processor:3.10"
    //для Intellij Idea
    compileOnly "io.gitlab.hohserg.elegant.networking:annotation-processor:3.10"
}
```
Включите в своей ide процессоры аннотаций
+ Intellij Idea

![img.png](img/idea_settings.png)
![img.png](img/idea_ap_settings.png)

# Использование
Клиент и сервер обмениваются между собой пачками информации, называемыми пакетами.
Описание сетевого взаимодействия при помощи ElegantNetworking также происходит в терминах пакетов.

Пример элегантного пакета:
```java
@ElegantPacket
public class PacketExample implements ClientToServerPacket {
    final int someValue1;
    final MyClass someValue2;
    final Map<String, MyClass> someValue3;
    
    public PacketExample(int someValue1, MyClass someValue2, Map<String, MyClass> someValue3){
        this.someValue1=someValue1;
        this.someValue2=someValue2;
        this.someValue3=someValue3;
    }

    @Override
    public void onReceive(EntityPlayerMP player) {
        //обработка пакета
    }
}

//отправка пакета
new PacketExample(1, new MyClass(...), ImmutableMap.of(...)).sendToServer();
```
ElegantNetworking заостряет ваше внимание на следующих аспектах:
+ Что передавать
+ От кого и кому передавать
+ Как обрабатывать принятые данные

### Что передавать
Каждый элегантный пакет представляет из себя структуру данных, экземплярами которой будет происходить обмен.
В примере выше показан простой дата-класс с тремя полями.
Чаще всего не требует что-то сложнее, однако ElegantNetworking позволяет передавать довольно сложные структуры данных.
Подробнее: [Какие классы могут быть авто-сериализуемыми](https://github.com/ElegantNetworking/ElegantNetworkingRoot/wiki/Auto-serialization-and-what-it-can#%D0%9A%D0%B0%D0%BA%D0%B8%D0%B5-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D1%8B-%D0%BC%D0%BE%D0%B3%D1%83%D1%82-%D0%B1%D1%8B%D1%82%D1%8C-%D0%B0%D0%B2%D1%82%D0%BE-%D1%81%D0%B5%D1%80%D0%B8%D0%B0%D0%BB%D0%B8%D0%B7%D1%83%D0%B5%D0%BC%D1%8B%D0%BC%D0%B8)

В случае, если фреймворк не может передавать определенную структуру данных будет выдана ошибка компиляции.
Подробнее: [Часто возникающие ошибки](https://github.com/ElegantNetworking/ElegantNetworkingRoot/wiki/Auto-serialization-and-what-it-can#%D0%A7%D0%B0%D1%81%D1%82%D0%BE-%D0%B2%D0%BE%D0%B7%D0%BD%D0%B8%D0%BA%D0%B0%D1%8E%D1%89%D0%B8%D0%B5-%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B8)

### От кого и кому передавать
Каждый элегантный пакет может реализовать интерфейсы ClientToServerPacket или ServerToClientPacket.
Эти интерфейсы задают направление передачи и предоставляет пакету методы отправки
+ `ClientToServerPacket` - с клиента на сервер
  + `.sendToServer()`
+ `ServerToClientPacket` - с сервера на клиент
  + `.sendToPlayer(player)` - конкретному игроку
  + `.sendToClients()` - всем игрокам
  + `.sendPacketToAllAround(world, x,y,z, range)` - всем игрокам в радиусе вокруг точки
  + `.sendToDimension(world)` - всем игрокам в измерении
  + `.sendToChunk(world, chunkX, chunkZ)` - всем игрокам, которые находятся в пределах view distance вокруг чанка
  
При попытке отправить пакет с неподходящей стороны будет брошено исключение

### Как обрабатывать принятые данные
Каждый элегантный пакет имеет метод onReceive, который вызывается при получении пакета.
Этот метод может содержать любую логику обработки принятых данных.
