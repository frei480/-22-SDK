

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyToolBar ](ipropertytoolbar.md) > [Интерфейс IPropertyTabs ](ipropertytabs.md) > [IPropertyTabs - свойства ](ipropertytabs_props.md) SystemTab - Интерфейс системной вкладки | Scroll [ [ [ ](ipropertytabs_methods.md "К следующему разделу")](ipropertytabs_props.md "На уровень выше")](ipropertytabs_item.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertytabs.md)

Интерфейс системной вкладки.

Тип данных: указатель на интерфейс [IPropertyTab](ipropertytab.md).

Синтаксис Automation:

| SystemTab = iObject.SystemTab | Получить свойство ([* ](1.md)) |
| --- | --- |
| SystemTab = iObject.GetSystemTab() | Получить свойство([**](2.md)) |
  
Синтаксис COM:

| iObject->get_SystemTab(&SystemTab) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Системную вкладку можно получить для процессных параметров. Для системной вкладки можно установить свойства:

•Visible - видимость закладки Панели свойств, т.е. сделать закладку невидимой. Caption- изменить заголовок вкладки Панели свойств.

•Caption- заголовок вкладки Панели свойств.

•Image - установить битмап на вкладке.

•ResModule - модуль с ресурсом битмапа, если битмап задан в виде идентификатора ресурса библиотеки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |