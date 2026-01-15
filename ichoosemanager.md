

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Подсветка и выделение объектов ](ba1952824.md) Интерфейс IChooseManager | Scroll [ [ [ ](ichoosemanager_props.md "К следующему разделу")](ba1952824.md "На уровень выше")](ba1952824.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс менеджера выбора (подсветки) объектов.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IChooseManager](ichoosemanager.md)

Описание:

Интерфейс позволяет осуществлять выбор (подсветку) объектов. Используется при создании отчета по выбранным объектам.

Примечание:

Интерфейс является дополнительным для интерфейса таблицы отчетов [IReport](ireport.md). Интерфейс можно получить посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif](recomendation.md)) и у интерфейса документа 3D с помощью свойства [IKompasDocument3D::ChooseManager](ikompasdocument3d_choosemanager.md), а также у дополнительного интерфейса документа 2D с помощью свойства [IKompasDocument2D1::ChooseManager](ikompasdocument2d1_choosemanager.md).

Подразделы:

[IChooseManager - свойства ](ichoosemanager_props.md)

[IChooseManager - методы ](ichoosemanager_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |