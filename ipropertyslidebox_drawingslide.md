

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertySlideBox ](ipropertyslidebox.md) > [IPropertySlideBox - свойства ](ipropertyslidebox_props.md) DrawingSlide - Отображаемый слайд | Scroll [ [ [ ](ipropertyslidebox_height.md "К следующему разделу")](ipropertyslidebox_props.md "На уровень выше")](ipropertyslidebox_checkboxvisibility.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertyslidebox.md)

Тип данных: VARIANT (long или BSTR).

Синтаксис Automation:

| DrawingSlide = iObject.DrawingSlide | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.DrawingSlide = DrawingSlide | Установить свойство ([* ](1.md)) |
| DrawingSlide = iObject.GetDrawingSlide() | Получить свойство([**](2.md)) |
| iObject.SetDrawingSlide (DrawingSlide) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DrawingSlide (&DrawingSlide) | Получить свойство |
| --- | --- |
| iObject->put_DrawingSlide (DrawingSlide) | Установить свойство |
  
Значение свойства:

Идентификатор или указатель на группу, документ (тип значения long), или полный путь к файлу (тип значения BSTR) документа или текстового файла с описанием слайда.  
---  
  
Примечание:

Тип отображаемого объекта определяется свойством [SlideType](ipropertyslidebox_slidetype.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |