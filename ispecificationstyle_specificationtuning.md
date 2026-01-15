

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationStyle ](ispecificationstyle.md) > [ISpecificationStyle - свойства ](ispecificationstyle_props.md) SpecificationTuning - Настройки спецификации | Scroll [ [ [ ](ispecificationstyle_styleid1.md "К следующему разделу")](ispecificationstyle_props.md "На уровень выше")](ispecificationstyle_sortsectiondown.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationstyle.md)

Тип данных: указатель на интерфейс [ISpecificationTuning](ispecificationtuning.md) настроек спецификации

Синтаксис Automation:

| SpecificationTuning = iObject.SpecificationTuning | Получить свойство ([* ](1.md)) |
| --- | --- |
| SpecificationTuning = iObject.GetSpecificationTuning() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_SpecificationTuning (&SpecificationTuning) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения. Полученные настройки будут соответствовать настройкам, описанным для данного стиля в библиотеке стилей. Для получения настроек описания спецификации в документе надо брать настройки непосредственно у описания [ISpecificationDescription::SpecificationTuning](ispecificationdescription_specificationtuning.md), т.к. они могут отличатся от настроек стиля.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |