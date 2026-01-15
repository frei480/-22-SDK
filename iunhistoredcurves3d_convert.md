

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IUnhistoredCurves3D ](iunhistoredcurves3d.md) > [IUnhistoredCurves3D - методы ](iunhistoredcurves3d_methods.md) Convert - Создает кривую без истории по кривой | Scroll [ [ [ ](iunhistoredcurves3d_load.md "К следующему разделу")](iunhistoredcurves3d_methods.md "На уровень выше")](iunhistoredcurves3d_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iunhistoredcurves3d.md)

Синтаксис Automation:

LPDISPATCH Convert( IModelObject * Curve, BOOL DeleteSource );

Синтаксис COM:

HRESULT Convert( IModelObject * Curve, BOOL DeleteSource, IUnhistoredCurve3D ** Result );

Возвращаемое значение:

|  | указатель на интерфейс кривой без истории [IUnhistoredCurve3D](iunhistoredcurve3d.md) |
| --- | --- |
  
Входные параметры:

| Curve | \- указатель на исходную кривую, |
| --- | --- |
| DeleteSource | \- удалить исходную кривую. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |