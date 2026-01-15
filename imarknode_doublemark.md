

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMarkNode ](imarknode.md) > [IMarkNode - свойства ](imarknode_props.md) DoubleMark - Признак марки | Scroll [ [ [ ](imarknode_marknodes.md "К следующему разделу")](imarknode_props.md "На уровень выше")](imarknode_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imarknode.md)

Тип данных: BOOL

Синтаксис Automation:

| DoubleMark = iObject.DoubleMark | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.DoubleMark = DoubleMark | Установить свойство ([* ](1.md)) |
| DoubleMark = iObject.GetDoubleMark() | Получить свойство ([**](2.md)) |
| iObject.SetDoubleMark( DoubleMark ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DoubleMark(&DoubleMark) | Получить свойство |
| --- | --- |
| iObject->put_DoubleMark( DoubleMark) | Установить свойство |
  
Значения свойства:

| TRUE | \- двойная окружность, |
| --- | --- |
| FALSE | \- одинарная. |
  
Примечание:

Свойство используется для узлов типов ksMarkCirle и ksMarkRefCirle из перечисления [ksMarkNodeEnum](ksmarknodeenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |