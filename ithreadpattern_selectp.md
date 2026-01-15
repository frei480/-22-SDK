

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IThreadPattern ](ithreadpattern.md) > [IThreadPattern - методы ](ithreadpattern_methods.md) SelectP - Cписок шагов резьбы для данного диаметра | Scroll [ [ [ ](ithreadpattern_selectparameters.md "К следующему разделу")](ithreadpattern_methods.md "На уровень выше")](ithreadpattern_selectdiameters.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ithreadpattern.md)

Синтаксис Automation:

VARIANT SelectP( double NominalDiameter);

Синтаксис COM:

HRESULT SelectP( double NominalDiameter, VARIANT * Result );

Возвращаемое значение:

Массив SafeAttray типа (VT_ARRAY | VT_R8)

со списком значений шагов для заданного диаметра и текущего стандарта.

Входные параметры:

| NominalDiameter | \- номинальный диаметр резьбы. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |