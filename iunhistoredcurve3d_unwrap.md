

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IUnhistoredCurve3D ](iunhistoredcurve3d.md) > [IUnhistoredCurve3D - методы ](iunhistoredcurve3d_methods.md) Unwrap - Построить развертку | Scroll [ [ [ ](iuserfolder.md "К следующему разделу")](iunhistoredcurve3d_methods.md "На уровень выше")](iunhistoredcurve3d_replace.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iunhistoredcurve3d.md)

Синтаксис Automation:

BOOL Unwrap( VARIANT Placement, double X, double Y, double Z, double Accuracy );

Синтаксис COM:

HRESULT Unwrap( VARIANT Placement, double X, double Y, double Z, double Accuracy, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Placement | \- положение плоскости, на которой требуется построить развертку, |
| --- | --- |
| X, Y, Z | \- координаты начала построения развертки, |
| Accuracy | \- точность. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |