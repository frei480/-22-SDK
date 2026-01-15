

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с таблицей ](table_toler_fncts_common.md) ksSetToleranceColumnText - Задать текст ячейки допуска формы | Scroll [ [ [ ](table.md "К следующему разделу")](table_toler_fncts_common.md "На уровень выше")](kssettableborderstyle.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kssettolerancecolumntext_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksSetToleranceColumnText](ksdocument2d_kssettolerancecolumntext.md).

Синтаксис:

int ksSetToleranceColumnText (unsigned int numb, TextLineParam *par);

Входные параметры:

| numb | \- номер ячейки, |
| --- | --- |
  
Выходные параметры:

| par | \- указатель на структуру параметров строки текста [TextLineParam](structtextlineparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Функция используется в режиме редактирования допуска формы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |