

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IThreadsParameters ](ithreadsparameters.md) > [IThreadsParameters - методы ](ithreadsparameters_methods.md) Init - Инициализация параметров стандартной резьбы | Scroll [ [ [ ](ithreaddialogparam.md "К следующему разделу")](ithreadsparameters_methods.md "На уровень выше")](ithreadsparameters_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ithreadsparameters.md)

Синтаксис Automation:

BOOL Init( BSTR StandardFileName, double Diameter, double Pitch );

Синтаксис COM:

HRESULT Init( BSTR StandardFileName, double Diameter, double Pitch, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачи. |
| --- | --- |
  
Входные параметры:

| StandardFileName | \- имя таблицы стандарта резьбы, |
| --- | --- |
| Diameter | \- номинальное значение диаметра, |
| Pitch | \- шаг. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |