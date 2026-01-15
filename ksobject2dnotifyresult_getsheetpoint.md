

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksObject2DNotifyResultIObject2DNotifyResult ](ksobject2dnotifyresult.md) > [ksObject2DNotifyResult - методы ](ksobject2dnotifyresult_methods.md) GetSheetPoint - Получить координаты точки в системе координат листа | Scroll [ [ [ ](ksobject2dnotifyresult_iscopy.md "К следующему разделу")](ksobject2dnotifyresult_methods.md "На уровень выше")](ksobject2dnotifyresult_getscale.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksobject2dnotifyresult.md)

Синтаксис Automation:

BOOL GetSheetPoint (BOOL from, double *x, double *y);

Синтаксис COM:

BOOL GetSheetPoint (BOOL from, double *x, double *y);

Входные параметры:

| from | \- TRUE - начало сдвига, центр поворота, центр масштабирования, первая точка оси симметрии, начало копирования, \- FALSE - конец сдвига, вторая точка оси симметрии, конец копирования. |
| --- | --- |
  
Выходные параметры:

| x, y, | \- значения координат точки в системе координат листа. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |