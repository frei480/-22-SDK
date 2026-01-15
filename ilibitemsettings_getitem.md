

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа с настройками ](adjstment.md) > [Интерфейс ILibItemSettings ](ilibitemsettings.md) > [ILibItemSettings - методы ](ilibitemsettings_methods.md) GetItem - Получить элемент библиотеки и признак использования по индексу | Scroll [ [ [ ](ilibitemsettings_getitems.md "К следующему разделу")](ilibitemsettings_methods.md "На уровень выше")](ilibitemsettings_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibitemsettings.md)

Синтаксис Automation:

double GetItem( VARIANT index, BOOL * use );

Синтаксис COM:

HRESULT GetItem( VARIANT Index, BOOL * Use, double * Result );

Входные параметры:

| Index | \- индекс в массиве VT_I4, либо уникальный номер элемента VT_R8, |
| --- | --- |
| use | \- признак использования. |
  
Возвращаемое значение:

| Уникальный номер элемента | \- в случае успешного завершения, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |