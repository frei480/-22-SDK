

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationCommentObjects ](ispecificationcommentobjects.md) > [ISpecificationCommentObjects - методы ](ispecificationcommentobjects_methods.md) Attach - Добавить вспомогательный объект спецификации в коллекцию прикрепленных объектов (Для базового объекта) | Scroll [ [ [ ](ispecificationcommentobjects_copyspecificationobject.md "К следующему разделу")](ispecificationcommentobjects_methods.md "На уровень выше")](ispecificationcommentobjects_addwithparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcommentobjects.md)

Синтаксис Automation:

BOOL Attach( LPDISPATCH spcObj );

Синтаксис COM:

HRESULT Attach ([in]ISpecificationCommentObject* spcObj,

[out, retval] BOOL* PRes);

Входные параметры:

| spcObj | \- указатель на интерфейс прикрепляемого вспомогательного объекта спецификации. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод работает только для коллекции взятой у базового объекта СП.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |