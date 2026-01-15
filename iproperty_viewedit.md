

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Свойства ](ba1946975.md) > [Интерфейс IProperty ](iproperty.md) > [IProperty - методы ](iproperty_methods.md) ViewEdit - Выводится диалог для просмотра и редактирования свойства | Scroll [ [ [ ](iproperty_update.md "К следующему разделу")](iproperty_methods.md "На уровень выше")](iproperty_setvaluerange.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iproperty.md)

Синтаксис Automation:

BOOL ViewEdit(OLE_HANDLE Parent, BOOL readOnly );

Синтаксис COM:

HRESULT ViewEdit( OLE_HANDLE Parent, BOOL ReadOnly, BOOL * Res );

Синтаксис Automation:

| Parent | \- дескриптор окна (может быть задан ноль - признак главного окна), |
| --- | --- |
| ReadOnly | \- диалог только на чтение свойства. |
  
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