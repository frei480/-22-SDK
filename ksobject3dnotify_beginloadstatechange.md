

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий документа-модели ksObject3DNotify/IObject3DNotify ](ksobject3dnotify.md) > [ksObject3DNotify - события ](ksobject3dnotify_events.md) BeginLoadStateChange - Начало изменения типа загрузки | Scroll [ [ [ ](ksobject3dnotify_beginplacementchanged.md "К следующему разделу")](ksobject3dnotify_events.md "На уровень выше")](ksobject3dnotify_begindelete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksobject3dnotify.md)

Синтаксис Automation:

BOOL BeginLoadStateChange( LPDISPATCH obj, long loadState );

Синтаксис COM :

BOOL BeginLoadStateChange( IUnknown* obj, long loadState );

Входные параметры:

| obj | \- объект-вставка модели, для которой изменяется вариант загрузки, |
| --- | --- |
| index | \- индекс стандартного или пользовательского набора загрузки. |
  
Возвращаемое значение:

| TRUE | \- запретить переключение, |
| --- | --- |
| FALSE | \- разрешить переключение. |
  
Примечание

У сборки есть умолчательные стандартные наборы, индексы которых соответствуют перечислению [ksLoadStateEnum](ksloadstateenum.md). Кроме этого могут быть еще и пользовательские наборы

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |