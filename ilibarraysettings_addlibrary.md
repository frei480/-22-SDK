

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа с настройками ](adjstment.md) > [Интерфейс ILibArraySettings ](ilibarraysettings.md) > [ILibArraySettings - методы ](ilibarraysettings_methods.md) AddLibrary - Добавить библиотеку и признак использования | Scroll [ [ [ ](ilibarraysettings_getlibrary.md "К следующему разделу")](ilibarraysettings_methods.md "На уровень выше")](ilibarraysettings_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibarraysettings.md)

Синтаксис Automation:

BOOL AddLibrary( LPCTSTR fileName, BOOL use );

Синтаксис COM:

HRESULT AddLibrary( BSTR FileName, BOOL Use, BOOL* Result );

Входные параметры:

| fileName | \- полный путь к библиотеке на диске VT_BSTR, |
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