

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescription ](ispecificationdescription.md) > [ISpecificationDescription - свойства ](ispecificationdescription_props.md) ShowAllObjects - Показывать все объекты | Scroll [ [ [ ](ispecificationdescription_showonsheet.md "К следующему разделу")](ispecificationdescription_props.md "На уровень выше")](ispecificationdescription_performancename.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescription.md)

Тип данных: BOOL

Синтаксис Automation:

| ShowAllObjects = iObject.ShowAllObjects | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ShowAllObjects = ShowAllObjects | Установить свойство ([* ](1.md)) |
| ShowAllObjects = iObject.GetShowAllObjects() | Получить свойство ([**](2.md)) |
| iObject.SetShowAllObjects (ShowAllObjects) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ShowAllObjects (&ShowAllObjects) | Получить свойство |
| --- | --- |
| iObject->put_ShowAllObjects ( ShowAllObjects) | Установить свойство |
  
Значения свойства:

| TRUE | \- отображаются все объекты в описании, |
| --- | --- |
| FALSE | \- одинаковые объекты отображаются одной строкой, а в колонке количество отображается. |
  
Примечание:

Свойство позволяет получить или установить состояние режима работы, в котором на экране отображаются все объекты спецификации, в том числе базовые объекты спецификации, имеющие одинаковую текстовую часть, а также базовые объекты спецификации, в настройках дополнительных параметров которых выключена опция показа объекта в таблице.

Одинаковые объекты могут иметь одинаковые или разные номера позиций, могут находиться в соседних строках или в разных местах таблицы (в пределах одного раздела спецификации). Если объекты с одинаковой текстовой частью находятся в разных разделах спецификации, то они считаются разными.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |