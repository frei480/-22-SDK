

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [ISurface - методы ](kssurface_methods.md) GetNurbsSurfaceParam - Получить NURBS-представление поверхности | Scroll [ [ [ ](kssurface_getparamumin.md "К следующему разделу")](kssurface_methods.md "На уровень выше")](kssurface_getnormal.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssurface.md)

Синтаксис Automation:

LPDISPATCH GetNurbsSurfaceParam();

Синтаксис COM:

LPNURBS3DPARAM GetNurbsSurfaceParam();

Возвращаемое значение:

|  | \- указатель на интерфейс [ksNurbsSurfaceParam](ksnurbssurfaceparam.md) или [INurbsSurfaceParam](ksnurbssurfaceparam.md). |
| --- | --- |
  
Примечание:

Метод позволяет получить параметры поверхности в NURBS-представлении. Для получения параметров поверхности в NURBS-представлении создается математическая Nurbs-поверхность, аналогичная заданной. Если заданная кривая является NURBS-поверхности, то возвращаются ее параметры без создания NURBS-представления.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |