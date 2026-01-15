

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyUserControl ](ipropertyusercontrol.md) > [IPropertyUserControl - свойства ](ipropertyusercontrol_props.md) FixWidth - Зафиксировать ширину элемента управления | Scroll [ [ [ ](ipropertyusercontrol_height.md "К следующему разделу")](ipropertyusercontrol_props.md "На уровень выше")](ipropertyusercontrol_fixheight.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertyusercontrol.md)

Тип данных: BOOL

Синтаксис Automation:

| FixWidth = iObject.FixWidth | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.FixWidth = FixWidth | Установить свойство ([* ](1.md)) |
| FixWidth = iObject.GetFixWidth() | Получить свойство([**](2.md)) |
| iObject.SetFixWidth(FixWidth) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_FixWidth(&FixWidth) | Получить свойство |
| --- | --- |
| iObject->put_FixWidth(FixWidth) | Установить свойство |
  
Значение свойства:

TRUE - размер элемента управления по ширине зафиксирован и равен значению, установленному в свойстве [Width](ipropertyusercontrol_width.md) \- Ширина элемента управления.

Примечание:

По умолчанию свойство имеет значение FALSE - размер элемента управления по ширине не зафиксирован. Свойство работает при горизонтальном размещении Панели свойств.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |