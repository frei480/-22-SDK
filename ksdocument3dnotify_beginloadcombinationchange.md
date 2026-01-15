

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий документа - модели ksDocument3DNotify/IDocument3DNotify ](ksdocument3dnotify.md) > [IDocument3DNotify - события ](ksdocument3dnotify_events.md) BeginLoadCombinationChange -Начало переключения типа загрузки | Scroll [ [ [ ](ksdocument3dnotify_loadcombinationchange.md "К следующему разделу")](ksdocument3dnotify_events.md "На уровень выше")](ksdocument3dnotify_beginchoicemarking.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3dnotify.md)

Синтаксис Automation:

BOOL BeginLoadCombinationChange( long index );

Синтаксис COM:

BOOL BeginLoadCombinationChange( long index );

Входные параметры:

| index | \- индекс стандартного или пользовательского набора загрузки. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- запретить переключение, |
| --- | --- |
| FALSE | \- разрешить переключение. |
  
Примечание

У сборки есть умолчательные стандартные наборы, индексы которых соответствуют перечислению [ksLoadStateEnum](ksloadstateenum.md). Кроме этого, могут быть еще и пользовательские наборы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |