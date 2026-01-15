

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс ITextLine ](itextline.md) > [ITextLine - методы ](itextline_methods.md) InsertHypertextReference - Добавить ссылку в текст | Scroll [ [ [ ](itextline_replacestr.md "К следующему разделу")](itextline_methods.md "На уровень выше")](itextline_find.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextline.md)

Синтаксис Automation:

LPDISPATCH InsertHypertextReference( long TextItemIndex,

IKompasAPIObject * Object,

ksHypertextTypeEnum Type,

BOOL Brackets,

long TextLineIndex,

long Precision,

double PropertyId);

Синтаксис COM:

HRESULT InsertHypertextReference( long TextItemIndex,

IKompasAPIObject * Object,

ksHypertextTypeEnum Type,

BOOL Brackets,

long TextLineIndex,

long Precision,

double PropertyId,

ITextItem ** Result );

Входные параметры:

| TextItemIndex | \- индекс компонента текста, |
| --- | --- |
| Object | \- объект, на который сделана ссылка, |
| Type | \- тип ссылки, |
| Brackets | \- признак скобок, |
| TextLineIndex | \- индекс строки в тексте, |
| Precision | \- точность вывода числовых значений, |
| PropertyId | \- идентификатор свойства. |
  
Возвращаемое значение:

\- указатель на интерфейс компонента текста, содержащего ссылку.  
---  
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |