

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksProcess2DNotify\IProcess2DNotify ](ksprocess2dnotify.md) > [События ](ksprocess2dnotify_events.md) GetMouseEnterLeavePoint - Запрос параметров точек для визуального определения места применения параметра | Scroll [ [ [ ](ksprocess2dnotify_endprocess.md "К следующему разделу")](ksprocess2dnotify_events.md "На уровень выше")](ksprocess2dnotify_deactivate.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksprocess2dnotify.md)

Синтаксис Automation:

BOOL GetMouseEnterLeavePoint( LPDISPATCH Control, long BtnID, long PointIndex, LPDISPATCH Parameters );

Синтаксис COM :

BOOL GetMouseEnterLeavePoint( LPUNKNOWN control, long btnID, long pointIndex, LPUNKNOWN parameters );

Входные параметры:

| index | \- индекс стандартного или пользовательского набора загрузки. |
| --- | --- |
  
Возвращаемое значение:

Не используется

Примечание

У сборки есть умолчательные стандартные наборы, индексы которых соответствуют перечислению [ksLoadStateEnum](ksloadstateenum.md). Кроме этого могут быть еще и пользовательские наборы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |