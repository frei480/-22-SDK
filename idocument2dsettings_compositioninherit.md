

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа с настройками ](adjstment.md) > [Интерфейс IDocument2DSettings ](idocument2dsettings.md) > [IDocument2DSettings - свойства ](idocument2dsettings_props.md) CompositionInherit - Наследовать состав родительского объекта | Scroll [ [ [ ](idocument2dsettings_decimaldelimitertype.md "К следующему разделу")](idocument2dsettings_props.md "На уровень выше")](idocument2dsettings_autosortobjectsparameters.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocument2dsettings.md)

Тип данных: BOOL

Синтаксис Automation:

| CompositionInherit = iObject.CompositionInherit | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.CompositionInherit = CompositionInherit | Установить свойство ([* ](1.md)) |
| CompositionInherit = iObject.GetCompositionInherit() | Получить свойство ([**](2.md)) |
| iObject.SetCompositionInherit (CompositionInherit) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_CompositionInherit (&CompositionInherit) | Получить свойство, |
| --- | --- |
| iObject->put_CompositionInherit (CompositionInherit) | Установить свойство. |
  
Примечание:

1\. Данное свойство используется, если свойству [LayersGroupWay](idocument2dsettings_layersgroupway.md) установлено значение wgLayersCharacteristics.

2\. Если установлено значение TRUE, то при создании группы свойств слоев будет выполнено следующее:

•если родительским элементом является группа свойств, то в новую группу будут скопированы все слои родительской группы и назначаемые им в данной группе свойства,

•если родительским элементом является вид, то новая группа будет содержать все слои вида и их свойства,

•если родительским элементом является корневой элемент Документ, то новая группа будет содержать все слои всех видов.

3\. Изменение способа группировки в документе приводит к необратимым изменениям созданных групп.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |