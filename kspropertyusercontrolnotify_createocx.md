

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksPropertyUserControlNotify/IPropertyUserControlNotify ](kspropertyusercontrolnotify.md) > [ksPropertyUserControlNotify - события ](propertyusercontrolnotify_events.md) CreateOCX - Создан элемент управления OCX | Scroll [ [ [ ](kspropertyusercontrolnotify_destroyocx.md "К следующему разделу")](propertyusercontrolnotify_events.md "На уровень выше")](propertyusercontrolnotify_events.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspropertyusercontrolnotify.md)

Синтаксис Automation:

BOOL CreateOCX (LPDISPATCH iOcx);

Входные параметры:

| iOcx | \- указатель на интерфейс IDispatch созданного элемента управления OCX. |
| --- | --- |
  
Возвращаемое значение:

|  | \- Не используется. |
| --- | --- |
  
Примечание:

1\. При обработке этого события библиотека может подписаться на события элемента управления OCX для осуществления взаимодействия с ним. Если библиотека подписалась на события элемента управления OCX, то она должна обязательно от них отписаться при получении события[ DestroyOCX](kspropertyusercontrolnotify_destroyocx.md).

2\. Индекс события задан в перечислении событий пользовательского элемента управления [ksPropertyUserControlNotifyEnum](kspropertyusercontrolnotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |