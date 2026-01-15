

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationObject ](ispecificationobject.md) > [ISpecificationObject - свойства ](ispecificationobject_props.md) IncrementPosition - Позиция объекта возрастает | Scroll [ [ [ ](ispecificationobject_nestedblock.md "К следующему разделу")](ispecificationobject_props.md "На уровень выше")](ispecificationobject_firstonsheet.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationobject.md)

Тип данных: BOOL

Синтаксис Automation:

| IncrementPosition = iObject.IncrementPosition | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.IncrementPosition = IncrementPosition | Установить свойство ([* ](1.md)) |
| IncrementPosition = iObject.GetIncrementPosition() | Получить свойство ([**](2.md)) |
| iObject.SetIncrementPosition (IncrementPosition) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_IncrementPosition (&IncrementPosition) | Получить свойство |
| --- | --- |
| iObject->put_IncrementPosition (IncrementPosition) | Установить свойство |
  
Значения свойства:

| TRUE | \- номер позиции объекта должен быть на единицу больше номера позиции предшествующего ему объекта, |
| --- | --- |
| FALSE | \- номер позиции объекта совпадает с номером позиции предыдущего объекта. |
  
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