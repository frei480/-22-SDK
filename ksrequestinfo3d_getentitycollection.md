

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [IRequestInfo - методы ](ksrequestinfo3d_methods.md) GetEntityCollection - Получить указатель на интерфейс массива объектов, указанных в процессе | Scroll [ [ [ ](ksrequestinfo3d_getfiltercallback.md "К следующему разделу")](ksrequestinfo3d_methods.md "На уровень выше")](irequestinfo_getdynamicfiltering.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo3d.md)

Синтаксис Automation:

LPDISPATCH GetEntityCollection();

Синтаксис COM:

LPENTITYCOLLECTION GetEntityCollection();

Возвращаемое значение:

|  | \- указатель на интерфейс [ksEntityCollection](ksentitycollection.md) или [IEntityCollection](ksentitycollection.md). |
| --- | --- |
  
Примечание:

В возвращаемом массиве контроль выключен, что позволяет добавлять в массив нулевые указатели.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |