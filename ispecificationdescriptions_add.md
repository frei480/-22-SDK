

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescriptions ](ispecificationdescriptions.md) > [ISpecificationDescriptions - методы ](ispecificationdescriptions_methods.md) Add - Добавить новое описание спецификации в документ и в коллекцию | Scroll [ [ [ ](ispecificationsectionstyles.md "К следующему разделу")](ispecificationdescriptions_methods.md "На уровень выше")](ispecificationdescriptions_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescriptions.md)

Синтаксис Automation:

LPDISPATCH Add (BSTR LayoutName,

long StyleID,

BSTR SpcName,

ISpecificationDescription);

Синтаксис COM:

HRESULT Add ([in] BSTR LayoutName,

[in] long StyleID,

[in] BSTR SpcName,

[out, retval] ISpecificationDescription** Result);

Входные параметры:

| LayoutName | \- имя библиотеки стилей, |
| --- | --- |
| StyleID | \- номер стиля в библиотеке стилей, |
| SpcName | \- имя документа спецификации, связанного с описанием спецификации в документе. |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс [ISpecificationDescription](ispecificationdescription.md) описания спецификации. |
| --- | --- |
  
Примечание:

К одному документу могут быть добавлены описания спецификации только разных стилей. Если LayoutName и StyleID не заданы, то добавляется описание спецификации по умолчанию, если оно не было создано ранее.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |