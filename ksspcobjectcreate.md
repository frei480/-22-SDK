

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSpcObjectCreate - Создать объект спецификации в графическом документе | Scroll [ [ [ ](ksspcobjectcreatew.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksspcmassaw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksspcobjectcreate_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksSpcObjectCreate](ksspecification_ksspcobjectcreate.md).

Синтаксис:

int ksSpcObjectCreate (char * nameLib,

unsigned int styleNumb,

unsigned short secNumb,

unsigned short subSecNumb,

double numb,

unsigned char typeObj);

Входные параметры:

| nameLib | \- имя библиотеки стилей спецификации, |
| --- | --- |
| styleNumb | \- номер стиля спецификации в библиотеке, |
| secNumb | \- номер раздела, |
| subSecNumb | \- номер подраздела, |
| numb | \- для базового объекта - тип атрибута, который задан по ключам, или 0, для вспомогательного объекта - номер базового объекта, к которому прикрепляется вспомогательный, либо 0, |
| typeObj | \- тип строки спецификации (0- базовый объект, 1 – вспомогательный объект). |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

1\. Объект спецификации - составной объект. Его создание завершается функцией [ksSpcObjectEnd](ksspcobjectend.md).

2\. При использовании Unicode следует использовать функцию [ksSpcObjectCreateW](ksspcobjectcreatew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |