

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksGetSpcObjForGeomWithLimit - Получить указатель на объект спецификации, подключенный к данному графическому объекту с ограничениями по номеру раздела и типу атрибута | Scroll [ [ [ ](ksspecification_ksgetspcobjgeometry.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_ksgetspcobjforgeom.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksGetSpcObjForGeomWithLimit](ksgetspcobjforgeomwithlimit.md).

Синтаксис Automation:

long ksGetSpcObjForGeomWithLimit (BSTR nameLib,

long numb,

long obj,

short equal,

short first,

long section,

double attrTypeNumb);

Входные параметры:

| nameLib | \- имя библиотеки стилей спецификации, |
| --- | --- |
| numb | \- номер стиля спецификации в библиотеке, |
| obj | \- указатель на графический объект или группу объектов (0 - макроэлемент редактирования), |
| equal | \- признак вхождения геометрии в состав объекта: 1 - геометрия идентична геометрии объекта спецификации, 0 - геометрия входит в объект спецификации, |
| first | \- 1 - первый объект, 0 - следующий объект, |
| section | \- номер раздела, в котором нужно найти объект (0 - номер не ограничивается), |
| attrTypeNumb | \- номер типа атрибута, для которого нужно найти объект (0 - номер не ограничивается). |
  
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