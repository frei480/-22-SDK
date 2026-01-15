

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) Интерфейс спецификации ksSpecification | Scroll [ [ [ ](ksspecification_methods.md "К следующему разделу")](cb1747230.md "На уровень выше")](cb1747230.md "К предыдущему разделу") |
| --- | --- |
  
[События...](ksspecificationnotify_events.md)

Интерфейс для работы со спецификацией.

Примечания:

1\. Для [Автоматизации](automation.md) используется интерфейс ksSpecification.

2\. Для COM используется интерфейс [ISpecification3D](ispecification3d.md) и группа экспортных функций. Указатель на интерфейс ISpecification3D можно получить из интерфейса [IDocument3D](ksdocument3d.md) через стандартную функцию QueryInterface.

3\. Указатель на интерфейс можно получить при помощи методов [ksDocument2D::GetSpecification](ksdocument2d_getspecification.md), [ksSpcDocument::GetSpecification](ksspcdocument_getspecification.md), [ksDocument3D::GetSpecification](ksdocument3d_getspecification.md).

4\. События интерфейса позволяют контролировать редактирование описаний спецификации. В Automation источником событий для подписки на данный интерфейс является объект ksSpecification. В COM источником для подписки является документ (графический, документ-модель, спецификация).

Смотрите также:

•[ksDocument2D](ksdocument2d.md),

•[ksDocument3D](ksdocument3d.md),

•[ksSpcDocument](ksspcdocument.md).

Подразделы:

[ksSpecification - методы ](ksspecification_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |