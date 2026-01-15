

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Макрообъекты ](bb2346750.md) > [Интерфейс IMacroObject ](imacroobject.md) > [IMacroObject - методы ](imacroobject_methods.md) SetPlacement - Установить точку привязки и угол поворота системы координат макроэлемента | Scroll [ [ [ ](imacroobject_transformangletoview.md "К следующему разделу")](imacroobject_methods.md "На уровень выше")](imacroobject_getplacement.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imacroobject.md)

Синтаксис Automation:

BOOL SetPlacement( double X,

double Y,

double Angle,

BOOL * MirrorSymmetry );

Синтаксис COM:

HRESULT SetPlacement( double X,

double Y,

double Angle,

BOOL * MirrorSymmetry,

BOOL * Result );

Входные параметры:

| X, Y | \- координаты точки привязки, |
| --- | --- |
| Angle | \- угол поворота макроэлемента, |
| MirrorSymmetry | \- признак зеркальной симметрии объекта (NULL – не изменять признак). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет установить точку привязки и угол поворота макроэлемента.

Смотрите также:

Рекомендации по обеспечению корректного редактирования библиотекой макроэлементов, [геометрия которых зеркально отражена относительно исходного ее построения](mirrored_macro.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |