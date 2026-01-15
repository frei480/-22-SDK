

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс дополнительных параметров для событий документа-модели ksDocument3DNotifyResult/IDocument3DNotifyResult ](ksdocument3dnotifyresult.md) > [ksDocument3DNotifyResult - методы ](ksdocument3dnotifyresult_methods.md) GetNotifyObject - Получить объект, для которого посылается событие | Scroll [ [ [ ](ksdocument3dnotifyresult_getnotifyobjecttype.md "К следующему разделу")](ksdocument3dnotifyresult_methods.md "На уровень выше")](ksdocument3dnotifyresult_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3dnotifyresult.md)

Синтаксис Automation:

LPDISPATCH GetNotifyObject();

Синтаксис COM:

IUnknown* GetNotifyObject();

Возвращаемое значение:

В зависимости от типа объекта, возвращаемого методом [GetNotifyObjectType ](ksdocument3dnotifyresult_getnotifyobjecttype.md)возвращается:

| тип объекта | Интерфейс, |
| --- | --- |
| o3d_part | \- [IPart](kspart.md) или [ksPart](kspart.md), |
| o3d_body | \- [IBody](ksbody.md) или [ksBody](ksbody.md), |
| o3d_uknown | \- NULL. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |