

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ISpecification3D ](ispecification3d.md) > [ISpecification3D - методы ](ispecification3d_methods.md) SpcIncludePart - Подключить трехмерный компонент (деталь или подсборку) к объекту спецификации | Scroll [ [ [ ](kscomponentpositioner.md "К следующему разделу")](ispecification3d_methods.md "На уровень выше")](ispecification3d_getspcobjforgeomwithlimit.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecification3d.md)

Синтаксис COM:

BOOL SpcIncludePart (LPPART part,

BOOL fillTexts);

Входные параметры:

| part | \- указатель на интерфейс компонента [IPart](kspart.md), |
| --- | --- |
| fillTexts | \- признак автоматического заполнения: наименование, обозначение, масса из свойств ksPart: TRUE - автозаполнение включено, FALSE - выключено. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Синтаксис Automation:

[D3SpcIncludePart](ksspecification_d3spcincludepart.md)

Примечание:

Если при подключении компонента присылается флаг fillTexts = true, в объекте спецификации взводится флаг [ISpecificationBaseObject::SyncronizeWithProperties](ispecificationbaseobject_syncronizewithproperties.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |