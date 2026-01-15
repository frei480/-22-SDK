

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcObjForGeomWithLimit - Получить указатель на объект спецификации, подключенный к данному графическому объекту с ограничениями по номеру раздела и типу атрибута | Scroll [ [ [ ](ksgetspcobjforgeomwithlimitw.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcobjforgeom.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetspcobjforgeomwithlimit_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcObjForGeomWithLimit](ksspecification_ksgetspcobjforgeomwithlimit.md).

Синтаксис:

reference ksGetSpcObjForGeomWithLimit (char * nameLib,

unsigned int numb,

reference obj,

unsigned char equal,

unsigned char first,

unsigned short section,

double attrTypeNumb);

Входные параметры:

| nameLib | \- имя библиотеки стилей спецификации, |
| --- | --- |
| numb | \- номер стиля спецификации в библиотеке, |
| obj | \- указатель на графический объект или группу объектов (если obj = 0, функция работает с макроэлементом редактирования), |
| equal | \- признак вхождения геометрии в состав объекта: 1 - геометрия идентична геометрии объекта спецификации, 0 - геометрия входит в объект спецификации, |
| first | \- 1 -первый объект, 0 - следующий объект |
| section | \- номер раздела, в котором нужно найти объект (0 - номер не ограничивается), |
| attrTypeNumb | \- номер типа атрибута, для которого нужно найти объект (0 - номер не ограничивается). |
  
Возвращаемое значение:

|  | \- указатель на объект спецификации. |
| --- | --- |
  
Примечания:

1\. Данный метод - только для графических документов.

2\. В настоящий момент метод реализован только для equal = 1.

3\. При использовании Unicode следует использовать функцию [ksGetSpcObjForGeomWithLimitW](ksgetspcobjforgeomwithlimitw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |