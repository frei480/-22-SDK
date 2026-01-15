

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcObjForGeom - Получить указатель объекта СП по геометрии для текущего графического документа | Scroll [ [ [ ](ksgetspcobjforgeomwithlimit.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcobjectsummarycounttext.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksspcobjectcreate_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcObjForGeom](ksspecification_ksgetspcobjforgeom.md).

Синтаксис:

reference ksGetSpcObjForGeom (char * nameLib,

unsigned int numb,

reference obj,

unsigned char equal,

unsigned char first);

Входные параметры:

| nameLib | \- имя библиотеки стилей спецификации, |
| --- | --- |
| numb | \- номер стиля спецификации в библиотеке, |
| obj | \- указатель на графический объект или группу объектов (0 - макроэлемент редактирования), |
| equal | \- признак вхождения геометрии в состав объекта: 1 - геометрия идентична геометрии объекта спецификации, 0 - геометрия входит в объект спецификации, |
| first | \- 1 -первый объект, 0 - следующий объект. |
  
Возвращаемое значение:

|  | \- указатель на объект спецификации. |
| --- | --- |
  
Примечания:

1\. Данный метод - только для графических документов.

2\. В настоящий момент метод реализован только для equal = 1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |