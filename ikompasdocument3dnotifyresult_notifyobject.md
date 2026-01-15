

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс IKompasDocument3DNotifyResult ](ikompasdocument3dnotifyresult.md) > [IKompasDocument3DNotifyResul - свойства ](ikompasdocument3dnotifyresult_events.md) NotifyObject - Тип объекта | Scroll [ [ [ ](ikompasdocument3dnotifyresult_requestfilestype.md "К следующему разделу")](ikompasdocument3dnotifyresult_events.md "На уровень выше")](ikompasdocument3dnotifyresult_notifyobjecttype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument3dnotifyresult.md)

Тип данных: указатель на интерфейс [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| NotifyObject = Object.NotifyObject | Получить свойство ([* ](1.md)) |
| --- | --- |
| NotifyObject = Object.GetNotifyObject() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_NotifyObject( &NotifyObject ) | Получить свойство |
| --- | --- |
  
Возвращаемое значение:

В зависимости от типа объекта, возвращаемого методом [NotifyObjectType](ikompasdocument3dnotifyresult_notifyobjecttype.md) возвращается:

| тип объекта | Интерфейс |
| --- | --- |
| o3d_part | \- [IPart7](ipart7.md) |
| o3d_body | \- [IBody7](ibody7.md) |
| o3d_uknown | \- NULL |
  
Примечание.

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |