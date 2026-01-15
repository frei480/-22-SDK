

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Работа с макроэлементами и библиотечными макроэлементами ](cm1919792.md) > [Внешние воздействия на библиотечный элемент ](cm1819576.md) > [Интерфейс ILibPropertyObject ](ilibpropertyobject.md) > [ILibPropertyObject - методы ](ilibpropertyobject_methods.md) GetMouseEnterLeavePoint - Запрос параметров точек для визуального определения места применения параметра | Scroll [ [ [ ](ilibpropertyobject_getproperty.md "К следующему разделу")](ilibpropertyobject_methods.md "На уровень выше")](ilibpropertyobject_getgroupname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibpropertyobject.md)

Синтаксис:

BOOL GetMouseEnterLeavePoint( int propertyId, long pointIndex, LPUNKNOWN parameters );

Входные параметры:

| propertyId | \- идентификатор свойства, |
| --- | --- |
| pointIndex | \- индекс точки, |
| parameters | \- интерфейс параметров отображения точки [IMouseEnterLeaveParameters](imouseenterleaveparameters.md). |
  
Примечание:

Функция вызывается при наведении на редактор свойства, если установлен признак [PropertyParam](propertyparam.md) .needMouseEnterLeaveMessage.

Функция позволяет подсветить в чертеже одну или несколько точек применения контрола.

Функция вызывается в цикле с увеличением индекса точки pointIndex пока библиотека не вернет FALSE, как признак завершения получения параметров точек.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |