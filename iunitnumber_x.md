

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IUnitNumber ](iunitnumber.md) > [IUnitNumber - свойства ](iunitnumber_props.md) X - Координата номера узла по Х | Scroll [ [ [ ](iunitnumber_y.md "К следующему разделу")](iunitnumber_props.md "На уровень выше")](iunitnumber_textup.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iunitnumber.md)

Тип данных: double

Синтаксис Automation:

| X = iObject.X; | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.X = X; | Установить свойство ([* ](1.md)) |
| X = iObject.GetX(); | Получить свойство ([**](2.md)) |
| iObject.SetX( X ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_X(&X); | Получить свойство |
| --- | --- |
| iObject->put_X( X ); | Установить свойство |
  
Примечание:

1\. Значение параметра зависит от текущей системы координат для объекта, задаваемой параметром [IDrawingObject::DrawingObjectParamType](idrawingobject_drawingobjectparamtype.md).

2\. Свойство позволяет считывать и устанавливать координату номера узла по X.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |