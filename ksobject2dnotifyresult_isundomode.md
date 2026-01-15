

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksObject2DNotifyResultIObject2DNotifyResult ](ksobject2dnotifyresult.md) > [ksObject2DNotifyResult - методы ](ksobject2dnotifyresult_methods.md) IsUndoMode - Признак работы команды Undo | Scroll [ [ [ ](kspropertymanagernotify.md "К следующему разделу")](ksobject2dnotifyresult_methods.md "На уровень выше")](ksobject2dnotifyresult_isredomode.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksobject2dnotifyresult.md)

Синтаксис Automation:

BOOL IsUndoMode();

Синтаксис COM:

BOOL IsUndoMode();

Возвращаемое значение:

| TRUE | \- если работает команда Undo. |
| --- | --- |
  
Примечание:

Свойство требуется проверять в событиях, если необходимо отличать событие, полученное от визуальной работы пользователя, от действий, вызванных командой Отменить.

Например, при отмене создания объекта посылается событие удаления объекта.

При отмене удаления объекта посылается событие создания объекта.

См. также: [ksObject2DNotifyResult::IsRedoMode](ksobject2dnotifyresult_isredomode.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |