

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с контекстной панелью и меню ](ap2038597.md) Интерфейс IProcessContextPanel | Scroll [ [ [ ](iprocesscontextpanel_propers.md "К следующему разделу")](ap2038597.md "На уровень выше")](icontextpanel_fillcomboboxstyle.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс контекстной панели процесса.

Иерархия:

IDispatch

[IProcessContextPanel](iprocesscontextpanel.md)

Примечание:

Интерфейс используется в событии [ksPropertyManagerNotify::FillContextPanel](kspropertymanagernotify_fillcontextpanel.md)

Интерфейс позволяет заменить обычное меню процесса на панель которая может содержать контролы Панели свойств.

Для использования контекстной панели в процессе нужно в событии [ksPropertyManagerNotify::GetContextMenuType](kspropertymanagernotify_getcontextmenutype.md) вернуть константу ksProcessContextPanel из перечисления [ksProcessContextMenuType](ksprocesscontextmenutype.md) .

Подразделы:

[IProcessContextPanel - методы ](iprocesscontextpanel_propers.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |