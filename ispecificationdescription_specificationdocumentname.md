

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescription ](ispecificationdescription.md) > [ISpecificationDescription - свойства ](ispecificationdescription_props.md) SpecificationDocumentName - Имя подключенного файла документа спецификации | Scroll [ [ [ ](ispecificationdescription_specificationstyle.md "К следующему разделу")](ispecificationdescription_props.md "На уровень выше")](ispecificationdescription_showexcludedobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescription.md)

Тип данных: BSTR

Синтаксис Automation:

| DocumentName = iObject.SpecificationDocumentName | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.SpecificationDocumentName = DocumentName | Установить свойство ([* ](1.md)) |
| DocumentName = iObject.GetSpecificationDocumentName() | Получить свойство ([**](2.md)) |
| iObject.SetSpecificationDocumentName (DocumentName) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_SpecificationDocumentName (&DocumentName) | Получить свойство |
| --- | --- |
| iObject->put_SpecificationDocumentName (DocumentName) | Установить свойство |
  
Примечание:

1\. Свойство позволяет получить и установить полное имя файла документа спецификации подключенной к данному чертежу или сборке. Доступно только для чертежа или сборки.

2\. После изменения параметров оформления нужно вызвать метод [Update](ispecificationdescription_update.md), чтобы новые данные вступили в силу.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |