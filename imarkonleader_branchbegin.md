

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMark ](imark.md) > [IMark - свойства ](imark_props.md) > [Y - Координата точки привязки марки по Y ](imark_y.md) > [Интерфейс IMarkOnLeader ](imarkonleader.md) > [IMarkOnLeader - свойства ](imarkonleader_props.md) BranchBegin - Начало ответвления | Scroll [ [ [ ](imarkonleader_branchcount.md "К следующему разделу")](imarkonleader_props.md "На уровень выше")](imarkonleader_arrowtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imarkonleader.md)

Тип данных: BOOL

Синтаксис Automation:

| BranchBegin = iObject.BranchBegin | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.BranchBegin = BranchBegin | Установить свойство ([* ](1.md)) |
| BranchBegin = iObject.GetBranchBegin() | Получить свойство ([**](2.md)) |
| iObject.SetBranchBegin(BranchBegin) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_BranchBegin(&BranchBegin) | Получить свойство |
| --- | --- |
| iObject->put_BranchBegin( BranchBegin) | Установить свойство |
  
Значения свойства:

| TRUE | \- от начала полки, |
| --- | --- |
| FALSE | \- от конца полки. |
  
Примечание.

Свойство задает признак начала ответвления.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |