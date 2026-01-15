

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyList ](ipropertylist.md) > [IPropertyList - свойства ](ipropertylist_props.md) ReadOnly - Запрет редактирования значения | Scroll [ [ [ ](ipropertylist_sort.md "К следующему разделу")](ipropertylist_props.md "На уровень выше")](ipropertylist_precision.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertylist.md)

Тип данных: BOOL.

Синтаксис Automation:

| ReadOnly = iObject.ReadOnly | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ReadOnly = ReadOnly | Установить свойство ([* ](1.md)) |
| ReadOnly = iObject.GetReadOnly() | Получить свойство([**](2.md)) |
| iObject.SetReadOnly (ReadOnly) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ReadOnly (&ReadOnly) | Получить свойство |
| --- | --- |
| iObject->put_ReadOnly (ReadOnly) | Установить свойство |
  
Значение свойства:

| TRUE | \- ввод нового значения с клавиатуры в раскрывающийся список запрещен; элемент управления работает в режиме DropList, |
| --- | --- |
| FALSE | \- ввод нового значения с клавиатуры в раскрывающийся список разрешен; элемент управления работает в режиме DropDown, |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |