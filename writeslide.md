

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) WriteSlide - Записать выделенные объекты чертежа в формате векторного слайда КОМПАС | Scroll [ [ [ ](writeslidew.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](strresultw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](writeslide_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksWriteSlide](kompasobject_kswriteslide.md).

Синтаксис:

int WriteSlide ( char *filename, unsigned int ID, double x, double y );

Входной параметр:

| filename | \- имя файла для записи, |
| --- | --- |
| ID | \- идентификатор слайда в файле ресурсов, |
| x,y | \- базовая точка. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

При использовании Unicode следует использовать функцию [WriteSlideW](writeslidew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |