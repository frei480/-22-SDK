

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [Параметры NURBS - поверхности (Интерфейсы ksNurbsSurfaceParam, INurbsSurfaceParam) ](ksnurbssurfaceparam.md) > [ksNurbsSurfaceParam - методы ](ksnurbssurfaceparam_methods.md) NurbsKnotCollection - Получить указатель на интерфейс массива узлов для NURBS-поверхности | Scroll [ [ [ ](ksnurbssurfaceparam_nurbspoint3dcollcollection.md "К следующему разделу")](ksnurbssurfaceparam_methods.md "На уровень выше")](ksnurbssurfaceparam_getperiodic.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksnurbssurfaceparam.md)

Синтаксис Automation:

LPDISPATCH GetKnotCollection (BOOL paramU);

Синтаксис COM:

LPNURBSKNOTCOLLECTION GetKnotCollection (BOOL paramU);

Входные параметры:

| paramU | TRUE | \- для параметра U, |
| --- | --- | --- |
| paramU | FALSE | \- для параметра V. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс [ksNurbsKnotCollection](ksnurbsknotcollection.md) или [INurbsKnotCollection](ksnurbsknotcollection.md). |
| --- | --- |
  
Примечание:

Значение paramU позволяет выбрать параметр представления поверхности U или V, для которого выполняется метод.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |