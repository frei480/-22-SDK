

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObjects ](ispecificationbaseobjects.md) > [ISpecificationBaseObjects - методы ](ispecificationbaseobjects_methods.md) CopySpecificationObject - Копирование объекта спецификации | Scroll [ [ [ ](ispecificationbaseobjects_getspecificationobjectsforgeom.md "К следующему разделу")](ispecificationbaseobjects_methods.md "На уровень выше")](ispecificationbaseobjects_addwithparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobjects.md)

Синтаксис Automation:

LPDISPATCH CopySpecificationObject( ISpecificationBaseObject * SpcObj, VARIANT Geometry );

Синтаксис COM:

HRESULT CopySpecificationObject( ISpecificationBaseObject * SpcObj, VARIANT Geometry, ISpecificationBaseObject ** Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс скопированного объекта. |
| --- | --- |
  
Входные параметры:

| SpcObj | \- копируемый объект, |
| --- | --- |
| Geometry | \- геометрия объекта спецификации (Объект VT_DISPATCH или список объектов VT_ARRAY | VT_DISPATCH). |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |