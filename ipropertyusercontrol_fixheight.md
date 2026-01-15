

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyUserControl ](ipropertyusercontrol.md) > [IPropertyUserControl - свойства ](ipropertyusercontrol_props.md) FixHeight - Зафиксировать высоту элемента управления | Scroll [ [ [ ](ipropertyusercontrol_fixwidth.md "К следующему разделу")](ipropertyusercontrol_props.md "На уровень выше")](ipropertyusercontrol_autosize.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertyusercontrol.md)

Тип данных: BOOL

Синтаксис Automation:

| FixHeight = iObject.FixHeight | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.FixHeight = FixHeight | Установить свойство ([* ](1.md)) |
| FixHeight = iObject.GetFixHeight() | Получить свойство([**](2.md)) |
| iObject.SetFixHeight(FixHeight) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_FixHeight(&FixHeight) | Получить свойство |
| --- | --- |
| iObject->put_FixHeight(FixHeight) | Установить свойство |
  
Значение свойства:

TRUE - размер элемента управления по высоте зафиксирован и равен значению, установленному в свойстве [Height](ipropertyusercontrol_height.md) \- Высота элемента управления.

Примечание:

По умолчанию свойство имеет значение FALSE - размер элемента управления по высоте не зафиксирован.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |