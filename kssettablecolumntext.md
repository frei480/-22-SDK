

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Простановка текстовых надписей ](cm1738402.md) > [Функции работы с текстовыми надписями и таблицами ](text_labels_fncts_common.md) ksSetTableColumnText - Задать текст ячейки таблицы | Scroll [ [ [ ](kssettextalign.md "К следующему разделу")](text_labels_fncts_common.md "На уровень выше")](ksgettextalign.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kssettablecolumntext_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksSetTableColumnText](ksdocument2d_kssettablecolumntext.md).

Синтаксис:

int ksSetTableColumnText (unsigned int numb, TextParam *par);

Входные параметры:

| numb | \- номер ячейки, |
| --- | --- |
  
Выходные параметры:

| par | \- указатель на структуру параметров строки текста [TextParam](structtextparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Функция используется в режиме редактирования таблицы:

ksOpenTable ();

ksSetTableColumnText ();

EndObj ();

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |