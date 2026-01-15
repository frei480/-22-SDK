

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObject ](ispecificationbaseobject.md) > [ISpecificationBaseObject - свойства ](ispecificationbaseobject_props.md) DrawPosition - Показывать позицию | Scroll [ [ [ ](ispecificationbaseobject_editsourceobject.md "К следующему разделу")](ispecificationbaseobject_props.md "На уровень выше")](ispecificationbaseobject_draw.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobject.md)

Тип данных: BOOL

Синтаксис Automation:

| DrawPosition = iObject.DrawPosition | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.DrawPosition = DrawPosition | Установить свойство ([* ](1.md)) |
| DrawPosition = iObject.GetDrawPosition() | Получить свойство ([**](2.md)) |
| iObject.SetDrawPosition( DrawPosition ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DrawPosition( &DrawPosition ) | Получить свойство |
| --- | --- |
| iObject->put_DrawPosition( DrawPosition ) | Установить свойство |
  
Значения свойства:

| TRUE | \- в колонке "Позиция" объекта отображается ее содержимое, |
| --- | --- |
| FALSE | \- колонка "Позиция" будет показываться пустой. |
  
Примечание:

Свойство позволяет скрыть номер позиции объекта в спецификации.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |