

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescription ](ispecificationdescription.md) > [ISpecificationDescription - свойства ](ispecificationdescription_props.md) ShowOnSheet - Показывать на листе | Scroll [ [ [ ](ispecificationdescription_showexcludedobjects.md "К следующему разделу")](ispecificationdescription_props.md "На уровень выше")](ispecificationdescription_showallobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescription.md)

Тип данных: BOOL

Синтаксис Automation:

| ShowOnSheet = iObject.ShowOnSheet | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ShowOnSheet = ShowOnSheet | Установить свойство ([* ](1.md)) |
| ShowOnSheet = iObject.GetShowOnSheet() | Получить свойство ([**](2.md)) |
| iObject.SetShowOnSheet (ShowOnSheet) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ShowOnSheet (&ShowOnSheet) | Получить свойство |
| --- | --- |
| iObject->put_ShowOnSheet (ShowOnSheet) | Установить свойство |
  
Значения свойства:

| TRUE | \- описание отображается на чертеже, |
| --- | --- |
| FALSE | \- описание не отображается на чертеже. |
  
Примечание:

1\. Свойство позволяет отобразить или скрыть спецификацию в чертеже.

2\. Свойство работает только в чертеже.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |