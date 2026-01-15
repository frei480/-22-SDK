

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) > [Интерфейс IAssociationView ](iassociationview.md) > [IAssociationView - методы ](iassociationview_methods.md) FindFaceEdges - Получить массив SAFEARRAY ассоциативных объектов ребер грани по точке в чертеже | Scroll [ [ [ ](iassociationview_setprojectionobjects.md "К следующему разделу")](iassociationview_methods.md "На уровень выше")](iassociationview_findface.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iassociationview.md)

Синтаксис Automation :

VARIANT FindFaceEdges( double X, double Y );

Синтаксис COM :

HRESULT FindFaceEdges( double X, double Y, VARIANT * Result );

Возвращаемое значение:

|  | \- объект (VT_DISPATCH) или Список объектов VT_ARRAY | VT_DISPATCH, VT_EMPTY - если объекты не найдены. |
| --- | --- |
  
Входные параметры:

| X, Y | \- координаты точки. |
| --- | --- |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |