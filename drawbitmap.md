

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) DrawBitmap - Отрисовать растровый слайд | Scroll [ [ [ ](drawslide.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](cursorcallbackw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](drawbitmap_drawslide_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksDrawBitmap](kompasobject_ksdrawbitmap.md).

Синтаксис:

int DrawBitmap ( void *Hwindow, unsigned int BitmapID );

Входной параметр:

| HWindow | \- дескриптор окна, в котором нужно отрисовать BITMAP-слайд, |
| --- | --- |
| BitmapID | \- идентификатор BITMAP в файле ресурсов. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |