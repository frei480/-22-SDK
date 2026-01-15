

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyMarking ](ipropertymarking.md) > [IPropertyMarking - методы ](ipropertymarking_methods.md) SetMarking - Обозначение исполнения | Scroll [ [ [ ](ipropertybmplist.md "К следующему разделу")](ipropertymarking_methods.md "На уровень выше")](ipropertymarking_getmarking.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymarking.md)

Синтаксис Automation:

BOOL SetMarking( ksVariantMarkingTypeEnum MarkingType, BSTR Marking );

Синтаксис COM:

HRESULT SetMarking( ksVariantMarkingTypeEnum MarkingType, BSTR Marking, BOOL * Result );

Входные параметры:

| MarkingType | \-- индекс части обозначения из перечисления [ksVariantMarkingTypeEnum,](ksvariantmarkingtypeenum.md) |
| --- | --- |
| Marking | \- текст обозначения. |
  
Примечание:

При передаче полного обозначения части обозначения нужно разделить разделителями |$

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |