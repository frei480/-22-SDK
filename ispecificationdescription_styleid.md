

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescription ](ispecificationdescription.md) > [ISpecificationDescription - свойства ](ispecificationdescription_props.md) StyleID - Номер стиля в библиотеке стилей | Scroll [ [ [ ](ispecificationdescription_methods.md "К следующему разделу")](ispecificationdescription_props.md "На уровень выше")](ispecificationdescription_specificationtuning.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescription.md)

Тип данных: long

Синтаксис Automation:

| StyleID = iObject.StyleID | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.StyleID = StyleID | Установить свойство ([* ](1.md)) |
| StyleID = iObject.GetStyleID() | Получить свойство ([**](2.md)) |
| iObject.SetStyleID (StyleID) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_StyleID (&StyleID) | Получить свойство |
| --- | --- |
| iObject->put_StyleID (StyleID) | Установить свойство |
  
Примечание:

1\. Свойство позволяет получить и установить номер стиля в библиотеке стилей, из которой будет взят стиль спецификации для данного описания (см. [LayoutName](ispecificationdescription_layoutname.md)).

2\. После изменения параметров оформления нужно вызвать метод [Update](ispecificationdescription_update.md), чтобы новые данные вступили в силу.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |