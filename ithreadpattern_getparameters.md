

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IThreadPattern ](ithreadpattern.md) > [IThreadPattern - методы ](ithreadpattern_methods.md) GetParameters - Получить параметры резьбы для заданного диаметра и шага | Scroll [ [ [ ](ithreadpattern_selectdiameters.md "К следующему разделу")](ithreadpattern_methods.md "На уровень выше")](ithreadpattern_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ithreadpattern.md)

Синтаксис Automation:

BSTR GetParameters( long Index, double * NominalDiameter, double * P, double * L, double * L1, double * L2 );

Синтаксис COM:

HRESULT GetParameters( long Index, double * NominalDiameter, double * P, double * L, double * L1, double * L2, BSTR * Result );

Возвращаемое значение:

|  | \- обозначение резьбы. |
| --- | --- |
  
Входные параметры:

| Index | \- индекс списка значений в базе стандартов. |
| --- | --- |
  
Выходные параметры:

| NominalDiameter | \- номинальный диаметр, |
| --- | --- |
| P | \- шаг резьбы, |
| L | \- рабочая длина резьбы, |
| L1 | \- длина смещения основной плоскости для внешней резьбы, |
| L2 | \- длина смещения основной плоскости для внутренней резьбы. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |