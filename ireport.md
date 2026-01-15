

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Таблицы отчетов ](ba1858294.md) Интерфейс IReport | Scroll [ [ [ ](ireport_props.md "К следующему разделу")](ba1858294.md "На уровень выше")](ba1858294.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс таблицы отчетов.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IReport](ireport.md)

Интерфейс можно получить у интерфейса ассоциативной таблицы при помощи свойства [IAssociationTable::Report](iassociationtable_report.md) или у интерфейса Менеджера свойств при помощи метода [IPropertyMng::GetReport](ipropertymng_getreport.md).

Посредством вызова метода [Unknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) у данного интерфейса можно получить дополнительные интерфейсы:

•[IReportParam](ireportparam.md) – Интерфейс параметров отчета,

•[IReportTable](ireporttable.md) – Интерфейс таблицы данных,

•[IChooseManager](ichoosemanager.md) – Интерфейс менеджера выбора (подсветки) объектов.

Подразделы:

[IReport - свойства ](ireport_props.md)

[IReport - методы ](ireport_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |