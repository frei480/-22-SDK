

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObject ](ispecificationbaseobject.md) > [ISpecificationBaseObject - методы ](ispecificationbaseobject_methods.md) IncludeGeometry - Добавить геометрию к объекту спецификации | Scroll [ [ [ ](ispecificationbaseobject_setmaterial.md "К следующему разделу")](ispecificationbaseobject_methods.md "На уровень выше")](ispecificationbaseobject_cleargeometry.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobject.md)

Синтаксис Automation:

BOOL IncludeGeometry( VARIANT PVal, BOOL FillText );

Синтаксис COM:

HRESULT IncludeGeometry( VARIANT PVal, BOOL FillText, BOOL * Result );

Входные параметры:

| PVal | \- Объект VT_DISPATCH или список объектов VT_ARRAY | VT_DISPATCH, |
| --- | --- |
| FillText | \- признак автоматического заполнения колонок: наименование, обозначение, масса взяты из свойств объекта. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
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