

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument1 ](ikompasdocument1.md) > [IKompasDocument1 - методы ](ikompasdocument1_methods.md) GetObjectId - Получить строковый идентификатор объекта | Scroll [ [ [ ](ikompasdocument1_getexternalfilesnamesex.md "К следующему разделу")](ikompasdocument1_methods.md "На уровень выше")](ikompasdocument1_findobjectbyid.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument1.md)

Синтаксис Automation:

BSTR GetObjectId( IKompasAPIObject * Object, IKompasAPIObject * Parent );

Синтаксис COM:

HRESULT GetObjectId( IKompasAPIObject * Object, IKompasAPIObject * Parent, BSTR * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Object | \- Указатель на интерфейс объекта [IKompasAPIObject](ikompasapiobject.md), |
| --- | --- |
| Parent | \- Владелец объекта, относительно которого нужно сформировать идентификатор. В текущей реализации не используется. Зарезервировано на будущее. |
  
Версия Компас v21

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |