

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


| [KGAX - ActiveX компонент](kgax.md) > [Интерфейсы](co1725258.md) > [Интерфейс _DKGAX ](_dkgax.md) > [Интерфейс _DKGAX - События ](_dkgaxeventscommon.md) OnKgMouseDblClick - Двойной щелчок мышью | Scroll [ [ [ ](_dkgaxevents_onkgstopcurrentprocess.md "К следующему разделу")](_dkgaxeventscommon.md "На уровень выше")](_dkgaxevents_onkgmouseup.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис Automation:

void OnKgMouseDblClick ([in]short nButton,

[in]short nShiftState,

[in]long x, [in]long y,

[out]VARIANT_BOOL* proceed );

Входные параметры:

| nButton | \- номер кнопки мыши, |
| --- | --- |
| nShiftState | \- признак нажатия кнопки Shift, |
| x, y | \- координаты мыши. |
  
Выходные параметры:

| proceed | \- использовать ли стандартную обработку нажатия кнопки мыши. |
| --- | --- |
  
Примечание:

Приложение может запретить обработку события системой КОМПАС. Для этого переменной proceed нужно присвоить значение FALSE.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |