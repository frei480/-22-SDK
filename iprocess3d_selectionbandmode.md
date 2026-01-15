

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IProcess3D ](iprocess3d.md) > [IProcess3D - свойства ](iprocess3d__propers.md) SelectionBandMode - Режим использования прямоугольной рамки для выделения объектов | Scroll [ [ [ ](iprocess3d_takeprocessobject.md "К следующему разделу")](iprocess3d__propers.md "На уровень выше")](iprocess3d_placement.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocess3d.md)

Тип данных: из перечисления [ksSelectionBandMode](ksselectionbandmode.md)

Синтаксис Automation:

| SelectionBandMode = Object.SelectionBandMode | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.SelectionBandMode = SelectionBandMode | Установить свойство ([* ](1.md)) |
| SelectionBandMode = Object.GetSelectionBandMode() | Получить свойство ([**](2.md)) |
| Object.SetSelectionBandMode( SelectionBandMode ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_SelectionBandMode( &SelectionBandMode) | Получить свойство |
| --- | --- |
| Object.put_SelectionBandMode( SelectionBandMode ) | Установить свойство |
  
Примечание:

Свойство позволяет включить режим группового выделения объектов рамкой в процессе.

При групповом селектировании рамкой будет посылаться событие [ksProcess3DNotify::ProcessingGroupObjects.](ksprocess3dnotify_processinggroupobjects.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |