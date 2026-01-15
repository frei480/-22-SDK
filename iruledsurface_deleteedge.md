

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IRuledSurface ](iruledsurface.md) > [IRuledSurface - методы ](iruledsurface_methods.md) DeleteEdge - Удаление ребра линейчатой поверхности | Scroll [ [ [ ](iruledsurface_getedgepointparam.md "К следующему разделу")](iruledsurface_methods.md "На уровень выше")](iruledsurface_addnewedge.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iruledsurface.md)

Синтаксис Automation:

BOOL DeleteEdge( long Index )

Синтаксис COM:

HRESULT DeleteEdge( long Index, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры

Index - индекс удаляемого ребра.

Метод позволяет удалить ребро, заданное по индексу.

Примечания:

1\. Оставшиеся ребра нумеруются заново.

2\. Удаление ребер невозможно, если в списке остались два ребра.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |