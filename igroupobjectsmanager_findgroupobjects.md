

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс IGroupObjectsManager](igroupobjectsmanager.md) > [IGroupObjectsManager - методы](igroupobjectsmanager_methods.md) FindGroupObjects - Получить список сгруппированных объектов | Scroll [ [ [ ](igroupobjectsmanager_findgroupobject.md "К следующему разделу")](igroupobjectsmanager_methods.md "На уровень выше")](igroupobjectsmanager_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](igroupobjectsmanager.md)

Синтаксис Automation:

VARIANT FindGroupObjects( ISpecificationBaseObject * ParentGroupObject );

Синтаксис COM:

HRESULT FindGroupObjects( ISpecificationBaseObject * ParentGroupObject, VARIANT * Result );

Возвращаемое значение:

|  | \- Базовые объекты в виде массива SAFEARRAY'я DISPATCH - VT_ARRAY | VT_DISPATCH. |
| --- | --- |
  
Входные параметры:

| ParentGroupObject | \- групповой объект спецификации [ISpecificationBaseObject](ispecificationbaseobject.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |