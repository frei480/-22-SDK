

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с таблицей ](table_toler_fncts_common.md) ksGetToleranceColumnText - Получить текст ячейки | Scroll [ [ [ ](ksopentable.md "К следующему разделу")](table_toler_fncts_common.md "На уровень выше")](ksgettableitemscount.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](func_red_dop_formy_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetToleranceColumnText](ksdocument2d_ksgettolerancecolumntext.md).

Синтаксис:

int ksGetToleranceColumnText (unsigned int *numb, TextLineParam *par);

Выходные параметры:

| numb | \- номер ячейки, |
| --- | --- |
| par | \- указатель на структуру параметров строки текста [TextLineParam](structtextlineparam.md). |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Функция используется в режиме редактирования допуска формы.

2\. Нумерация ячеек начинается с единицы.

3\. Если не определен номер ячейки с помощью функции [ColumnNumber](columnnumber.md), функция начинает работу с первой ячейки.

4\. После выполнения функции происходит смещение на следующую ячейку.

5\. Если par=0, все графы пройдены.

6\. После использования массив par->pTextItem желательно удалить.

7\. Если numb = NULL, функция возвращает номер графы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |