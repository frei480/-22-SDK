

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с таблицей ](table_toler_fncts_common.md) ksGetTableColumnText - Получить текст ячейки | Scroll [ [ [ ](ksgettableitemscount.md "К следующему разделу")](table_toler_fncts_common.md "На уровень выше")](ksgettableborderstyle.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](rab_with_tab_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetTableColumnText](ksdocument2d_ksgettablecolumntext.md).

Синтаксис:

int ksGetTableColumnText (unsigned int *numb, TextParam *par);

Выходные параметры:

| numb | \- номер ячейки, |
| --- | --- |
| par | \- указатель на структуру параметров текста [TextParam](structtextparam.md). |
  
Возвращаемое значение:

| указатель на динамический массив строк текста - TEXT_LINE_ARR | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- все графы пройдены, |
| номер графы | \- в случае ошибки. |
  
Примечание:

1\. Функция используется в режиме редактирования таблицы.

2\. Нумерация ячеек начинается с единицы.

3\. Если не определен номер ячейки с помощью функции [ColumnNumber](columnnumber.md), функция начинает работу с первой ячейки.

4\. После выполнения метода происходит смещение на следующую ячейку.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |