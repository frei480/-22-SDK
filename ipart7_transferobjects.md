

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - методы ](ipart7_methods.md) TransferObjects - Перенести в СК | Scroll [ [ [ ](ipart7_unload.md "К следующему разделу")](ipart7_methods.md "На уровень выше")](ipart7_getsummmatrix.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

Синтаксис Automation:

BOOL TransferObjects( VARIANT objects,

LPDISPATCH Lcs,

BOOL holdPosition );

Синтаксис COM:

HRESULT TransferObjects( VARIANT objects,

ILocalCoordinateSystem * Lcs,

VARIANT_BOOL holdPosition,

BOOL * Result );

Входные параметры:

| objects | \- объект или список SafeArray объектов которые требуется перенести в другую систему координат, |
| --- | --- |
| Lcs | \- указатель на интерфейс локальной системы координат [ILocalCoordinateSystem](ilocalcoordinatesystem.md), |
| holdPosition | \- сохранять положение. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха. |
| --- | --- |
  
Примечание:

1\. Метод позволяет перенести следующие объекты модели [IModelObject](imodelobject.md):

•3D точка,

•ломаная,

•сплайн,

•эскиз,

•импортированная поверхность,

•операция без истории,

•деталь заготовка,

•локальная система координат.

2\. Если объекты нужно перенести в систему координат детали, нужно в качестве параметра Lcs передать NULL.

3\. Если нужно перенести один объект, его можно передать в VARIANT-е как указатель на DISPATCH, тип VARIANT-а VT_DISPATCH.

4\. Если нужно перенести несколько объектов, нужно передать в VARIANT-е как указатель на массив SafeArray тип VARIANT-а VT_ARRAY | VT_DISPATCH.

5\. Если параметр holdPosition == TRUE, то положение объекта в документе не изменяется.

6\. Если параметр holdPosition == FALSE, то положение объекта будет задано относительно новой системы координат.

7\. Значение флага holdPosition может не учитываться при наличии ассоциативных связей объектов или особенностей создания объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |