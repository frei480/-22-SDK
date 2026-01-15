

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationObject ](ispecificationobject.md) > [ISpecificationObject - свойства ](ispecificationobject_props.md) AttachedDocuments - Присоединенные документы | Scroll [ [ [ ](ispecificationobject_blocknumberbyindex.md "К следующему разделу")](ispecificationobject_props.md "На уровень выше")](ispecificationobject_additionalsection.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationobject.md)

Тип данных: указатель на интерфейс [IAttachedDocuments](iattacheddocuments.md) коллекции присоединенных документов

Синтаксис Automation:

| AttachedDocuments = iObject.AttachedDocuments | Получить свойство ([* ](1.md)) |
| --- | --- |
| AttachedDocuments = iObject.GetAttachedDocuments() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_AttachedDocuments (&AttachedDocuments) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Получить коллекцию можно только для базовых и вспомогательных объектов спецификации, если в стиле для заданного раздела установлен признак ручное заполнение или чтение из основной надписи.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |