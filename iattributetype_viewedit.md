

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IAttributeType ](iattributetype.md) > [IAttributeType - методы ](iattributetype_methods.md) ViewEdit - Открыть диалог для просмотра и редактирования типа атрибута | Scroll [ [ [ ](icolumninfo.md "К следующему разделу")](iattributetype_methods.md "На уровень выше")](iattributetype_update.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattributetype.md)

Синтаксис Automation:

BOOL ViewEdit( OLE_HANDLE Parent,

BSTR Password,

BOOL ReadOnly );

Синтаксис COM:

HRESULT ViewEdit( OLE_HANDLE Parent,

BSTR Password,

BOOL ReadOnly,

BOOL *Result );

Выходные параметры:

| Parent | \- дескриптор главного окна системы КОМПАС, который можно получить с помощью функции [GetHWindow](gethwindow.md), |
| --- | --- |
| Password | \- пароль, |
| ReadOnly | \- TRUE - открыть диалог для просмотра, \- FALSE - открыть диалог для редактирования. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет открыть диалог для просмотра и редактирования типа атрибута.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |