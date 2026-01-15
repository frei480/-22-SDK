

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) ksDrawSlideEx - Отрисовать слайд (расширенная функция) | Scroll [ [ [ ](ksdrawslidefromfile.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](ksdrawkompastextw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksDrawSlideEx](kompasobject_ksdrawslideex.md).

Синтаксис:

int ksDrawSlideEx ( void *HWindow,

unsigned int SlideID,

HINSTANCE hInstance );

Входные параметры:

| HWindow | \- дескриптор окна, |
| --- | --- |
| SlideID | \- номер слайда в файле ресурсов приложения, |
| hInstance | \- NULL - отрисовка в текущей библиотеке, hInstance - в подключаемой. |
  
Возвращаемое значение:

| 1 | \- в случае успеха, |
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