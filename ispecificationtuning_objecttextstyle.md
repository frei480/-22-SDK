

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) ObjectTextStyle - Стиль текста объекта спецификации | Scroll [ [ [ ](ispecificationtuning_performanceblocktextstylefirst.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_nestingblocktextstylenext.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: указатель на интерфейс [ITextStyle](itextstyle.md) параметров стиля текста

Синтаксис Automation:

| ObjectTextStyle = iObject.ObjectTextStyle | Получить свойство ([* ](1.md)) |
| --- | --- |
| ObjectTextStyle = iObject.GetObjectTextStyle() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ObjectTextStyle (&ObjectTextStyle) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Позволяет получить параметры шрифта текстовой части объектов спецификации, отличающиеся от параметров шрифта в оформлении. Имеет смысл, если свойство [UserTextStyle](ispecificationtuning_usertextstyle.md) имеет значение TRUE.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |