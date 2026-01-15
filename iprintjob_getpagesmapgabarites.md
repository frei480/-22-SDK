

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


| [API интерфейсов. Версия 7](applicate.md) > [Печать ](bh1473974.md) > [Интерфейс IPrintJob ](iprintjob.md) > [IPrintJob - методы ](iprintjob_methods.md) GetPagesMapGabarites - Получить размеры карты страниц | Scroll [ [ [ ](iprintjob_removesheets.md "К следующему разделу")](iprintjob_methods.md "На уровень выше")](iprintjob_getpagegabarites.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprintjob.md)

Синтаксис Automation:

BOOL GetPagesMapGabarites( long * WPageCount,

long * HPageCount );

Синтаксис COM:

HRESULT GetPagesMapGabarites( long * WPageCount,

long * HPageCount,

BOOL * Result );;

Выходные параметры:

| WPageCount | \- количество страниц по горизонтали, |
| --- | --- |
| HPageCount | \- количество страниц по вертикали. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получить размеры карты страниц - количество страниц по вертикали и горизонтали.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |