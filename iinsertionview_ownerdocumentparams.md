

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Вставки видов, фрагментов, OLE объектов ](bb2331024.md) > [Интерфейс IInsertionObject ](iinsertionobject.md) > [Интерфейс IInsertionView ](iinsertionview.md) > [IInsertionView - свойства ](iinsertionview_props.md) OwnerDocumentParams - Параметры документа | Scroll [ [ [ ](iinsertionview_thinlines.md "К следующему разделу")](iinsertionview_props.md "На уровень выше")](iinsertionview_createspcobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iinsertionview.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- отображать с параметрами документа владельца, |
| --- | --- |
| FALSE | \- отображать с параметрами документа источника. |
  
Синтаксис Automation:

| OwnerDocumentParams = Object.OwnerDocumentParams | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.OwnerDocumentParams = OwnerDocumentParams | Установить свойство ([* ](1.md)) |
| OwnerDocumentParams = Object.GetOwnerDocumentParams() | Получить свойство ([**](2.md)) |
| Object.SetOwnerDocumentParams( OwnerDocumentParams ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_OwnerDocumentParams( &OwnerDocumentParams ) | Получить свойство |
| --- | --- |
| Object.put_OwnerDocumentParams( OwnerDocumentParams ) | Установить свойство |
  
Примечание:

Свойство позволяет устанавливать и получать способ отображения параметров.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |