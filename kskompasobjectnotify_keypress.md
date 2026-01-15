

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksKompasObjectNotify/IKompasObjectNotify ](kskompasobjectnotify.md) > [ksKompasObjectNotify - события ](kskompasobjectnotify_events.md) KeyPress - Одиночное нажатие клавиши | Scroll [ [ [ ](kskompasobjectnotify_keyup.md "К следующему разделу")](kskompasobjectnotify_events.md "На уровень выше")](kskompasobjectnotify_keydown.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompasobjectnotify.md)

Синтаксис Automation:

BOOL KeyPress (long * key, BOOL sysKey);

Синтаксис COM:

BOOL KeyPress (long * key, BOOL sysKey);

Входные параметры:

| key | \- код нажатой клавиши, |
| --- | --- |
| flags | [\- ](key_flags.md)[флаг клавиатуры](key_flags.md), |
| sysKey | \- [признак нажатия системной клавиши](syskey.md). |
  
Выходные параметры:

| key | \- измененный код клавиши. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- разрешить обработку нажатой клавиши, |
| --- | --- |
| FALSE | \- запретить обработку нажатой клавиши. |
  
Примечание:

1\. Индекс события задан в [перечислении событий приложения...](kskompasobjectnotifyenum.md).

2\. Если syskey = false, была нажата обычная клавиша, что соответствует событию [WM_KEYUP](wm_keyup.md),[ если SYSKEY = true, была нажата системная клавиша, что соответствует событию ](wm_syskeyup.md)WM_SYSKEYUP.

3\. Если библиотека обработала событие нажатия клавиши и нужно запретить обработку события другими подписчиками, то нужно обнулить код клавиши т.е. *key = 0 и вернуть FALSE, если нужно запретить обработку события системой КОМПАС.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |