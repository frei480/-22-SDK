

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationCommentObjects ](ispecificationcommentobjects.md) > [ISpecificationCommentObjects - методы ](ispecificationcommentobjects_methods.md) AddWithParam - Добавить новый объект спецификации в коллекцию | Scroll [ [ [ ](ispecificationcommentobjects_attach.md "К следующему разделу")](ispecificationcommentobjects_methods.md "На уровень выше")](ispecificationcommentobjects_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcommentobjects.md)

Синтаксис Automation:

LPDISPATCH AddWithParam( ISpecificationObjectCreateParam * Param, ISpecificationBaseObject * ParentObject );

Синтаксис COM:

HRESULT AddWithParam( ISpecificationObjectCreateParam * Param, ISpecificationBaseObject * ParentObject, ISpecificationCommentObject * * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс [ISpecificationCommentObject](ispecificationcommentobject.md) вспомогательного объекта спецификации. |
| --- | --- |
  
Входные параметры:

| Param | \- Указатель на интерфейс расширенных параметров создания объекта спецификации [ISpecificationObjectCreateParam](ispecificationobjectcreateparam.md). |
| --- | --- |
| ParentObject | \- Указатель на базовый объект спецификации [ISpecificationBaseObject](ispecificationbaseobject.md), для которого добавляется комментарий. |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |