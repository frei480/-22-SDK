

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Вставки видов, фрагментов, OLE объектов ](bb2331024.md) > [Интерфейс IOleDrawingObject ](ioledrawingobject.md) > [IOleDrawingObject - методы ](ioledrawingobject_methods.md) GetPlacement - Получить местоположение объекта | Scroll [ [ [ ](ioledrawingobject_setplacement.md "К следующему разделу")](ioledrawingobject_methods.md "На уровень выше")](ioledrawingobject_doverb.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ioledrawingobject.md)

Синтаксис Automation:

BOOL GetPlacement( double * X,

double * Y,

double * Angle,

BOOL * MirrorSymmetry );

Синтаксис COM:

HRESULT GetPlacement( double * X,

double * Y,

double * Angle,

BOOL * MirrorSymmetry,

BOOL * Result );

Входные параметры:

| X, Y | \- координаты точки привязки, |
| --- | --- |
| Angle | \- угол поворота объекта, |
| MirrorSymmetry | \- признак зеркальной симметрии объекта. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получить точку привязки и угол поворота растрового объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |