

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument2D1 ](ikompasdocument2d1.md) > [IKompasDocument2D1 - методы ](ikompasdocument2d1_methods.md) ChangeObjectsOrder - Изменить порядок отрисовки объектов документа | Scroll [ [ [ ](ikompasdocument2d1_clearundo.md "К следующему разделу")](ikompasdocument2d1_methods.md "На уровень выше")](ikompasdocument2d1_addvariable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument2d1.md)

Синтаксис Automation:

BOOL ChangeObjectsOrder( VARIANT Objects, IDrawingObject * OrderObject, ksChangeOrderType OrderType );

Синтаксис COM:

HRESULT ChangeObjectsOrder( VARIANT Objects, IDrawingObject * OrderObject, ksChangeOrderType OrderType, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Objects | \- список объектов в виде SAFEARRAY'я DISPATCH - VT_ARRAY | VT_DISPATCH, |
| --- | --- |
| OrderObject | \- объект, относительно которого изменяется отрисовка объектов Objects [IDrawingObject](idrawingobject.md), |
| OrderType | \- тип изменения порядка объектов [ksChangeOrderType](kschangeordertype.md). |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |