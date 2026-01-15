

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Атрибуты ](attribute.md) > [Интерфейс IAttribute ](iattribute.md) > [IAttribute - методы ](iattribute_methods.md) Delete - Удалить атрибут | Scroll [ [ [ ](iattribute_deleterow.md "К следующему разделу")](iattribute_methods.md "На уровень выше")](iattribute_addrow.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iattribute.md)

Синтаксис Automation:

BOOL Delete( BSTR Password,

VARIANT Objects );

Синтаксис COM:

HRESULT Delete( BSTR Password,

VARIANT Objects

BOOL * Result );

Входные параметры:

| Password | \- пароль, |
| --- | --- |
| Objects | \- массив SAFEARRAY типа VT_ARRAY | VT_DISPATCH объектов, у которых надо удалить атрибут. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет удалить атрибут у объектов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |