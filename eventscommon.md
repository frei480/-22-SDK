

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) События в КОМПАС Общие сведения | Scroll [ [ [ ](kskompasobjectnotify5.md "К следующему разделу")](af1881424.md "На уровень выше")](af1881424.md "К предыдущему разделу") |
| --- | --- |
  
Генерация событий в КОМПАС осуществляется при помощи компактных интерфейсов событий, в которых события группируются по тематике. Подписка на события проводится во время подключения библиотеки при помощи предопределенной функции [LibInterfaceNotifyEntry()](libinterfacenotifyentry.md).

Для Automation реализация основана на стандартном механизме ConnectionPoint. Основные объекты, такие как [KompasObject](kompasobject.md), [ksDocument2D](ksdocument2d.md) и т.п., которые являются источниками событий, наследуют интерфейс IConnectionPointContainer, позволяют подписаться на один основной интерфейс и предоставляют дополнительные объекты-источники событий. Подписаться на события или отменить подписку можно стандартным способом при помощи методов интерфейса IConnectionPoint: IConnectionPoint::Advise и IConnectionPoint::Unadvise.

Для COM реализация основана на интерфейсах IUnknown, которые предоставляет библиотека. Подписаться на события или отменить подписку можно при помощи экспортных функций: [ksConnectionAdvise](ksconnectionadvise.md) и [ksConnectionUnadvise](ksconnectionunadvise.md).

Библиотека сама должна позаботиться о своевременной отписке от неактуальных событий. Например, в момент закрытия документа нужно обработать соответствующее событие и отписаться от всех событий, связанных с данным документом (см. таблицу связей). При закрытии приложения следует отписаться от всех событий.

[Интерфейс событий приложения...](kskompasobjectnotify.md)

[Интерфейс событий документа, работа с файлом...](ksdocumentfilenotify.md)

[Интерфейс событий документа-модели...](ksdocument3dnotify.md)

[Интерфейс событий графического документа...](ksdocument2dnotify.md)

[Интерфейс событий менеджера выделенных объектов...](ksselectionmngnotify.md)

[Интерфейс событий объектов графического документа...](ksobject2dnotify.md)

[Интерфейс событий объектов документа-модели...](ksobject3dnotify.md)

[Интерфейс событий основной надписи графического документа...](ksstampnotify.md)

[Интерфейс событий объекта спецификации...](ksspcobjectnotify.md)

[Интерфейс событий спецификации...](ksspecificationnotify.md)

[Интерфейс событий документа-спецификации...](ksspcdocumentnotify.md)

[Связь объектов системы с интерфейсами событий...](events_interfaces_links.md)

Подразделы:

[Интерфейс событий приложения ksKompasObjectNotify/IKompasObjectNotify ](kskompasobjectnotify5.md)

[Интерфейс событий документа; работа с файлом ksDocumentFileNotify/IDocumentFileNotify ](ksdocumentfilenotify.md)

[Интерфейсы событий графического документа ksDocument2DNotify/ IDocument2DNotify ](ksdocument2dnotify.md)

[Интерфейс событий объектов графических документов ksObject2DNotify/ IObject2DNotify ](ksobject2dnotify.md)

[Интерфейс событий документа - модели ksDocument3DNotify/IDocument3DNotify ](ksdocument3dnotify.md)

[Интерфейс событий документа-модели ksObject3DNotify/IObject3DNotify ](ksobject3dnotify.md)

[Интерфейс событий основной надписи графического документа ksStampNotify/IStampNotify ](ksstampnotify.md)

[Интерфейс событий менеджера выделенных объектов ksSelectionMngNotify/ISelectionMngNotify ](ksselectionmngnotify.md)

[Интерфейс событий документа-спецификации ksSpcDocumentNotify/ISpcDocumentNotify ](ksspcdocumentnotify.md)

[Интерфейс событий спецификации ksSpecificationNotify/ISpecificationNotify ](ksspecificationnotify.md)

[Интерфейс событий объекта спецификации ksSpcObjectNotify/ISpcObjectNotify ](ksspcobjectnotify.md)

[Интерфейс дополнительных параметров для событий документа-модели ksDocument3DNotifyResult/IDocument3DNotifyResult ](ksdocument3dnotifyresult.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |