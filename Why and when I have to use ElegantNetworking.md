# Почему и когда стоит использовать ElegantNetworking?

ElegantNetworking это фреймворк, упрощающий разработку сетевого взаимодействия в модах MinecraftForge

По сравнению со стандартным способом,
ElegantNetworking позволяет сделать это проще
и получить в результате чистый, понятный и короткий код.

Фичи
+ Auto-registration of packets
  + enough to mark packet class by annotation
  + you can forget about the channel and packet id's
+ Automatic serialization/deserialization
  + supported primitives, collections, data-classes(POJO) and algebric data types overall
    + exists able to override logic of serialization
+ Sendable data structure and receiving handler is localised in one place
  + one packet - one class
+ Design of api is offers to do not depend on the version of Minecraft
+ Compatible with obfuscators(less tested)


