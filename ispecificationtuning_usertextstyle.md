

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) UserTextStyle - Стиль текста объектов спецификации пользовательский | Scroll [ [ [ ](ispecificationtuning_methods.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_useadditionalblocks.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: BOOL

Синтаксис Automation:

| UserTextStyle = iObject.UserTextStyle | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.UserTextStyle = UserTextStyle | Установить свойство ([* ](1.md)) |
| UserTextStyle = iObject.GetUserTextStyle() | Получить свойство ([**](2.md)) |
| iObject.SetUserTextStyle (UserTextStyle) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_UserTextStyle (&UserTextStyle) | Получить свойство |
| --- | --- |
| iObject->put_UserTextStyle (UserTextStyle) | Установить свойство |
  
Значения свойства:

| TRUE | \- шрифт текстовой части объектов спецификации задается свойством [ObjectTextStyle](ispecificationtuning_objecttextstyle.md), |
| --- | --- |
| FALSE | \- шрифт текстовой части объектов спецификации будет таким, каким он был установлен по умолчанию в таблице спецификации. |
  
Примечание:

Позволяет определить, какой шрифт будет использоваться для отображения текстовой части объектов спецификации.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |