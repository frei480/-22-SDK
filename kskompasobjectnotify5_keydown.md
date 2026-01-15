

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий приложения ksKompasObjectNotify/IKompasObjectNotify ](kskompasobjectnotify5.md) > [ksKompasObjectNotify, IKompasObjectNotify - события ](kskompasobjectnotify5_events_.md) KeyDown - Клавиша нажата и удерживается нажатой | Scroll [ [ [ ](kskompasobjectnotify5_keypress.md "К следующему разделу")](kskompasobjectnotify5_events_.md "На уровень выше")](kskompasobjectnotify5_createdocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompasobjectnotify.md)

Синтаксис Automation:

BOOL KeyDown (long * key, long flags, BOOL sysKey);

Синтаксис COM:

BOOL KeyDown( long * key, long flags, BOOL sysKey);

Входные параметры:

| key | \- код нажатой клавиши, |
| --- | --- |
| flags | \- [флаг клавиатуры](key_flags.md), |
| sysKey | \- [признак нажатия системной клавиши](syskey.md). |
  
Выходные параметры:

| key | \- измененный код нажатой клавиши. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- разрешить обработку нажатой клавиши, |
| --- | --- |
| FALSE | \- запретить обработку нажатой клавиши. |
  
Примечание:

1\. Индекс события задан в [перечислении событий приложения...](kskompasobjectnotifyenum.md)

2\. Благодаря автоматическому повторению кода клавиши при удержании ее нажатой, до появления события [wm_keyup](wm_keyup.md) может выдаваться несколько событий [wm_keydown](wm_keydown.md). Значение разряда 30 параметра flags позволяет определить, было ли событие wm_keydown первым или является повторным во время удержания клавиши нажатой.

3\. Если библиотека обработала событие нажатия клавиши и нужно запретить обработку события другими подписчиками, то нужно обнулить код клавиши т.е. *key = 0 и вернуть FALSE, если нужно запретить обработку события системой КОМПАС.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |