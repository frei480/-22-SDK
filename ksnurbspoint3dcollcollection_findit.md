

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [Параметры точки для трехмерных NURBS (Интерфейсы ksNurbsPoint3dCollCollection, INurbsPoint3dCollCollection) ](ksnurbspoint3dcollcollection.md) > [INurbsPoint3dCollCollection - методы ](ksnurbspoint3dcollcollection_methods.md) FindIt - Получить индекс элемента в массиве | Scroll [ [ [ ](ksnurbspoint3dcollcollection_first.md "К следующему разделу")](ksnurbspoint3dcollcollection_methods.md "На уровень выше")](ksnurbspoint3dcollcollection_detachbyindex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksnurbspoint3dcollcollection.md)

Синтаксис Automation:

long FindIt (LPDISPATCH entity);

Возвращаемое значение:

| индекс элемента | \- если элемент найден в массиве, |
| --- | --- |
| -1 | \- если элемент не найден. |
  
Синтаксис COM:

unsigned long FindIt (LPNURBSPOINT3DCOLLECTION entity);

Возвращаемое значение:

| индекс элемента | \- если элемент найден в массиве, |
| --- | --- |
| SYS_MAX_UINT | \- если элемент не найден. |
  
Входные параметры:

| entity | \- указатель на интерфейс компонента [ksNurbsPoint3dCollection](ksnurbspoint3dcollection.md) или [INurbsPoint3dCollection](ksnurbspoint3dcollection.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |