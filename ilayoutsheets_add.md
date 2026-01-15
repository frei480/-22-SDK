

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Листы и оформление ](bb2345331.md) > [Интерфейс ILayoutSheets ](ilayoutsheets.md) > [ILayoutSheets - методы ](ilayoutsheets_methods.md) Add - Создать лист оформления (добавляет лист оформления в коллекцию) | Scroll [ [ [ ](ilayoutsheet.md "К следующему разделу")](ilayoutsheets_methods.md "На уровень выше")](ilayoutsheets_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayoutsheets.md)

Синтаксис Automation:

LPDISPATCH Add();

Синтаксис COM:

HRESULT Add ([out, retval] ILayoutSheet ** Result);

Возвращаемое значение:

|  | \- Указатель на интерфейс листа оформления [ILayoutSheet](ilayoutsheet.md). |
| --- | --- |
  
Примечание:

Лист оформления будет добавлен с умолчательными параметрами (заданными в настройках). Для изменения параметров листа в документе нужно задать его параметры и вызвать метод [ILayoutSheet::Update](ilayoutsheet_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |