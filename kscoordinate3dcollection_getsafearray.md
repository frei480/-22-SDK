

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейс коллекции трехмерных координат (Интерфейсы ksCoordinate3dCollection, ICoordinate3dCollection) ](kscoordinate3dcollection.md) > [ICoordinate3dCollection - методы ](kscoordinate3dcollection_methods.md) GetSafeArray - Сформировать массив SAFEARRAY координат точек | Scroll [ [ [ ](cb1715698.md "К следующему разделу")](kscoordinate3dcollection_methods.md "На уровень выше")](kscoordinate3dcollection_getcount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscoordinate3dcollection.md)

Синтаксис Automation:

BOOL GetSafeArray (VARIANT* pArray);

Синтаксис COM:

BOOL GetSafeArray (VARIANT* pArray);

Выходные параметры:

| pArray | \- одномерный массив вещественных чисел VT_ARRAR | VT_R8. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечания:

Координаты точек в полученном массиве лежат в следующей последовательности:

x0, y0, z0, x1, y1, z1, ...xi, yi, zi

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |