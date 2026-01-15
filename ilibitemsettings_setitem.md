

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа с настройками ](adjstment.md) > [Интерфейс ILibItemSettings ](ilibitemsettings.md) > [ILibItemSettings - методы ](ilibitemsettings_methods.md) SetItem - Установить признак использования | Scroll [ [ [ ](ilibitemsettings_setitems.md "К следующему разделу")](ilibitemsettings_methods.md "На уровень выше")](ilibitemsettings_getitemsex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibitemsettings.md)

Синтаксис Automation:

BOOL SetItem( VARIANT index, BOOL use );

Синтаксис COM:

HRESULT SetItem( VARIANT Index, BOOL Use, BOOL * Result );

Входные параметры:

| Index | \- индекс в массиве VT_I4, либо уникальный номер элемента VT_R8, |
| --- | --- |
| use | \- признак использования. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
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