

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс ICoupling ](icoupling.md) > [ICoupling - методы ](icouplingmethods.md) GetPoint - Получить координаты точки | Scroll [ [ [ ](icoupling_setpoint.md "К следующему разделу")](icouplingmethods.md "На уровень выше")](icoupling_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icoupling.md)

Синтаксис Automation:

BOOL GetPoint( long Index, double * X, double * Y, double * Z );

Синтаксис COM:

HRESULT GetPoint( long Index, double * X, double * Y, double * Z, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Входные параметры:

| long Index | \- индекс сечения в цепочке. |
| --- | --- |
  
Выходные параметры:

| X, Y, Z | \- координаты точки. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |