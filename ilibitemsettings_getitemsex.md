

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа с настройками ](adjstment.md) > [Интерфейс ILibItemSettings ](ilibitemsettings.md) > [ILibItemSettings - методы ](ilibitemsettings_methods.md) GetItemsEx - Получить массив всех элементов библиотек и признаков использования | Scroll [ [ [ ](ilibitemsettings_setitem.md "К следующему разделу")](ilibitemsettings_methods.md "На уровень выше")](ilibitemsettings_getitems.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibitemsettings.md)

Синтаксис Automation:

BOOL GetItemsEx( VARIANT * UniqIds, VARIANT * Uses, VARIANT * ItemNames, VARIANT * FileNames );

Синтаксис COM:

HRESULT GetItemsEx( VARIANT * UniqIds, VARIANT * Uses, VARIANT * ItemNames, VARIANT * FileNames, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Выходные параметры:

| UniqIds | \- массив уникальных номеров библиотек VT_ARRAY | VT_R8, |
| --- | --- |
| Uses | \- массив признаков использования VT_ARRAY | VT_BOOL, |
| ItemNames | \- массив имен элементов VT_ARRAY | VT_BSTR, |
| FileNames | \- массив имен файлов библиотек VT_ARRAY | VT_BSTR. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |