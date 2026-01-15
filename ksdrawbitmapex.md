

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) ksDrawBitmapEx - Отрисовать растровый слайд в заданном окне | Scroll [ [ [ ](ksdrawkompasdocument.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](gethwindow.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksDrawBitmapEx](kompasobject_ksdrawbitmapex.md).

Синтаксис:

int ksDrawBitmapEx ( void* HWindow,

unsigned int sldID,

HINSTANCE hInst )

Входной параметр:

| HWindow | \- дескриптор окна, в котором нужно отрисовать BITMAP-слайд, |
| --- | --- |
| sldID | \- идентификатор BITMAP-слайда в файле ресурсов, |
| hInst | \- hInstance текущей библиотеки или NULL, если она одна. |
  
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