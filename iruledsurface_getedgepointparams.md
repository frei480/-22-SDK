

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IRuledSurface ](iruledsurface.md) > [IRuledSurface - методы ](iruledsurface_methods.md) GetEdgePointParams - Получение параметров ребер линейчатой поверхности | Scroll [ [ [ ](iruledsurface_setedgepointparam.md "К следующему разделу")](iruledsurface_methods.md "На уровень выше")](iruledsurface_getedgepointparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iruledsurface.md)

Синтаксис Automation:

BOOL GetEdgePointParams( VARIANT * Points1,

VARIANT * T1,

VARIANT * Segments1,

VARIANT * AssociateVertexes1,

VARIANT * Points2,

VARIANT * T2, V

ARIANT * Segments2,

VARIANT * AssociateVertexes2 );

Синтаксис COM:

HRESULT GetEdgePointParams( VARIANT * Points1,

VARIANT * T1,

VARIANT * Segments1,

VARIANT * AssociateVertexes1,

VARIANT * Points2,

VARIANT * T2,

VARIANT * Segments2,

VARIANT * AssociateVertexes2,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры

| Points1 | \- массив SAFEARRAY VT_R8 - VT_ARRAY | VT_R8 координат вершин ребер на первой направляющей, |
| --- | --- |
| T1 | \- массив SAFEARRAY VT_R8 - VT_ARRAY | VT_R8 параметров вершин ребер на первой направляющей, |
| Segments1 | \- массив SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH сегментов первой направляющей, |
| AssociateVertexes1 | \- массив SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH вершин первой направляющей, связанных с вершинами, |
| Points2 | \- массив SAFEARRAY VT_R8 - VT_ARRAY | VT_R8 координат вершин ребер на второй направляющей, |
| T2 | \- массив SAFEARRAY VT_R8 - VT_ARRAY | VT_R8 параметров вершин ребер на второй направляющей, |
| Segments2 | \- массив SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH сегментов второй направляющей, |
| AssociateVertexes2 | \- массив SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH вершин второй направляющей, связанных с вершинами. |
  
Метод позволяет получать параметры ребер линейчатой поверхности.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |