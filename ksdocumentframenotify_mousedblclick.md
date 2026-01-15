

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksDocumentFrameNotify/IDocumentFrameNotify ](ksdocumentframenotify.md) > [ksDocumentFrameNotify, IDocumentFrameNotify - события ](ksdocumentframenotify_events.md) MouseDblClick - Двойной щелчок кнопкой мыши | Scroll [ [ [ ](ksdocumentframenotify_mousedown.md "К следующему разделу")](ksdocumentframenotify_events.md "На уровень выше")](ksdocumentframenotify_deactivate.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocumentframenotify.md)

Синтаксис Automation:

BOOL MouseDblClick (short nButton, short nShiftState, long x, long y);

Синтаксис COM:

BOOL MouseDblClick (short nButton, short nShiftState, long x, long y);

Входные параметры:

| nButton | \- тип кнопки (LEFT_BUTTON, RIGHT_BUTTON или MIDDLE_BUTTON), |
| --- | --- |
| nShiftState | \- комбинация нажатых системных кнопок клавиатуры (SHIFT_MASK, CTRL_MASK, ALT_MASK), |
| х,у | \- координаты в экранных пикселах. |
  
Возвращаемое значение:

|  | \- Не используется. |
| --- | --- |
  
Примечание:

Индекс события задан в перечислении событий окна документа [ksDocumentFrameNotifyEnum](ksdocumentframenotifyenum.md).

Значения системных кнопок, допустимых в комбинации параметра nShiftState:

| SHIFT_MASK | 0x01 |
| --- | --- |
| CTRL_MASK | 0x02 |
| ALT_MASK | 0x04 |
  
Значения типов кнопок мыши для параметра nButton:

| LEFT_BUTTON | 0x01 |
| --- | --- |
| RIGHT_BUTTON | 0x02 |
| MIDDLE_BUTTON | 0x04 |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |