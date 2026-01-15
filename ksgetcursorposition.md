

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции ввода параметров ](enter_params_common.md) ksGetCursorPosition - Получить координаты курсора | Scroll [ [ [ ](ksgetcursorlimit.md "К следующему разделу")](enter_params_common.md "На уровень выше")](ksexecdialspecialsymbol.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetcursorposition_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetCursorPosition](ksdocument2d_ksgetcursorposition.md)

Синтаксис:

int ksGetCursorPosition (double *x,

double *y,

int type);

Входные параметры:

| x,y | \- координаты курсора в миллиметрах, |
| --- | --- |
| type | \- признак способа определения координат: 0 - без учета привязок, 1 - с учетом привязок. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи или если курсор находится не на поле чертежа. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |