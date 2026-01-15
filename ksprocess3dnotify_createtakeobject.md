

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksProcess3DNotify\IProcess3DNotify ](ksprocess3dnotify.md) > [ksProcess3DNotify - события ](ksprocess3dnotify_events.md) CreateTakeObject - Создание объекта в подпроцессе | Scroll [ [ [ ](ksprocess3dnotify_deactivate.md "К следующему разделу")](ksprocess3dnotify_events.md "На уровень выше")](ksprocess3dnotify_activate.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksprocess3dnotify.md)

Синтаксис Automation:

BOOL CreateTakeObject( LPDISPATCH Object );

Синтаксис COM:

BOOL CreateTakeObject( LPUNKNOWN Object );

Возвращаемое значение:

| TRUE | \- если объект подходит. |
| --- | --- |
  
Входные параметры:

| Object | \- указатель на на созданный объект при использовании автоматизации указатель IModelObject, IMateConstraint3D в зависимости от типа подпроцесса, при использовании COM указатель IEntity, IMateConstraint в зависимости от типа подпроцесса. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |