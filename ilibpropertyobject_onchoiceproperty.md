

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Работа с макроэлементами и библиотечными макроэлементами ](cm1919792.md) > [Внешние воздействия на библиотечный элемент ](cm1819576.md) > [Интерфейс ILibPropertyObject ](ilibpropertyobject.md) > [ILibPropertyObject - методы ](ilibpropertyobject_methods.md) OnChoiceProperty - Событие запуска внешнего редактирования для пользовательского свойства | Scroll [ [ [ ](ilibpropertyobject_updateproperty.md "К следующему разделу")](ilibpropertyobject_methods.md "На уровень выше")](ilibpropertyobject_getproperty.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibpropertyobject.md)

Синтаксис COM:

BOOL OnChoiceProperty( PropertyParam * param );

Входные и выходные параметры:

| param | \- cтруктура параметров свойства [PropertyParam](propertyparam.md), |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- значение изменилось, |
| --- | --- |
| FALSE | \- значение не изменилось. |
  
Примечание:

1\. Идентификация свойства осуществляется по параметру propertyId в [PropertyParam](propertyparam.md).

2\. Событие вызывается для свойств с типом ksOPControlExternalEdit и ksOPControlExternalStringEdit из перечисления [ksObjectPropertyControlTypeEnum.](ksobjectpropertycontroltypeenum.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |