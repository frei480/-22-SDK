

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) LinkType - Режим связки сборки или чертежа со спецификацией | Scroll [ [ [ ](ispecificationtuning_nestingblocktextstylefirst.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_insertnull.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: из перечисления [ksSpecificationLinkTypeEnum](ksspecificationlinktypeenum.md)

Синтаксис Automation:

| LinkType = iObject.LinkType | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.LinkType = LinkType | Установить свойство ([* ](1.md)) |
| LinkType = iObject.GetLinkType() | Получить свойство ([**](2.md)) |
| iObject.SetLinkType (LinkType) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_LinkType (&LinkType) | Получить свойство |
| --- | --- |
| iObject->put_LinkType (LinkType) | Установить свойство |
  
Значения свойства:

| slNone | \- информация из подключенного сборочного чертежа не будет передаваться в спецификацию, однако чертеж будет по-прежнему подключен, и связь можно будет включить в любой момент, |
| --- | --- |
| slOnlyObjects | \- при сохранении подключенного чертежа, в который внесены изменения, касающиеся спецификации (созданы или отредактированы объекты спецификации), эти изменения будут переданы в спецификацию. |
| slWithPositionCalculate | \- после передачи изменений из чертежа в спецификацию в ней будет автоматически произведен расчет номеров позиций (в соответствии с последовательностью сортировки объектов), и новые номера позиций будут переданы в чертеж. |
  
Примечание:

Позволяет включать и блокировать связь, подключенных друг к другу документов - спецификации и модели (сборочного чертежа), и устанавливать тип этой связи.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |