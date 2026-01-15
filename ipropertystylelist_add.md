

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyStyleList ](ipropertystylelist.md) > [IPropertyStyleList - методы ](ipropertystylelist_methods.md) Add - Добавить массив стилей в список | Scroll [ [ [ ](ipropertystylelist_clearlist.md "К следующему разделу")](ipropertystylelist_methods.md "На уровень выше")](ipropertystylelist_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertystylelist.md)

Синтаксис Automation:

BOOL Add( VARIANT Styles );

Синтаксис COM:

HRESULT Add( VARIANT Styles, BOOL * Result );

Входные параметры:

| Styles | \- список стилей. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачи. |
| --- | --- |
  
Примечание:

Если добавляется один стиль, его можно передать как VT_I4.

Если требуется добавить несколько стилей, то нужно создать массив VT_ARRAY | VT_I4.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |