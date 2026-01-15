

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationObject ](ispecificationobject.md) > [ISpecificationObject - свойства ](ispecificationobject_props.md) FirstOnSheet - Размещать объект в начале нового листа спецификации | Scroll [ [ [ ](ispecificationobject_incrementposition.md "К следующему разделу")](ispecificationobject_props.md "На уровень выше")](ispecificationobject_columns.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationobject.md)

Тип данных: BOOL

Синтаксис Automation:

| FirstOnSheet = iObject.FirstOnSheet | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.FirstOnSheet = FirstOnSheet | Установить свойство ([* ](1.md)) |
| FirstOnSheet = iObject.GetFirstOnSheet() | Получить свойство ([**](2.md)) |
| iObject.SetFirstOnSheet (FirstOnSheet) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_FirstOnSheet (&FirstOnSheet) | Получить свойство |
| --- | --- |
| iObject->put_FirstOnSheet (FirstOnSheet) | Установить свойство |
  
Значения свойства:

| TRUE | \- объект спецификации разместить в начале новой страницы спецификации, |
| --- | --- |
| FALSE | \- объект спецификации разместить после предыдущего. |
  
Примечание:

1\. Свойство доступно только для базового и вспомогательного объекта спецификации.

2\. Изменение этого свойства вступит в силу после вызова метода [ISpecificationObject::Update](ispecificationobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |