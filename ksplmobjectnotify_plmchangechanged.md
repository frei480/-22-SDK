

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksPLMObjectNotify ](ksplmobjectnotify.md) > [ksPLMObjectNotify - методы ](ksplmobjectnotify_methods.md) PLMChangeChanged - Изменение признака отличия | Scroll [ [ [ ](ksplmobjectnotify_plmstatuschanged.md "К следующему разделу")](ksplmobjectnotify_methods.md "На уровень выше")](ksplmobjectnotify_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksplmobjectnotify.md)

Синтаксис Automation:

BOOL PLMChangeChanged( IDispatch* Object, long newValue );

Синтаксис COM :

HRESULT PLMChangeChanged( IDispatch* Object, long newValue, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Входные параметры:

| Object | \- объект версионирования, |
| --- | --- |
| newValue | \- новое значение признака отличия из перечисления [ksPLMChangesEnum.](ksplmchangesenum.md) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |