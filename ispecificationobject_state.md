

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationObject ](ispecificationobject.md) > [ISpecificationObject - свойства ](ispecificationobject_props.md) State - Состояние объекта | Scroll [ [ [ ](ispecificationobject_subsection.md "К следующему разделу")](ispecificationobject_props.md "На уровень выше")](ispecificationobject_section.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationobject.md)

Тип данных: из перечисления [ksSpecificationObjectStateEnum](ksspecificationobjectstateenum.md)

Синтаксис Automation:

| State = iObject.State | Получить свойство ([* ](1.md)) |
| --- | --- |
| State = iObject.GetState() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_State (&State) | Получить свойство |
| --- | --- |
  
Значения свойства:

| ssIndependent | \- объект создан в данном документе, |
| --- | --- |
| ssFromInsert | \- объект пришел из вставки другого документа (фрагмента, детали или подсборки), |
| ssEdit | \- объект из вставки другого документа, но редактировался в данном документе. |
  
Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |