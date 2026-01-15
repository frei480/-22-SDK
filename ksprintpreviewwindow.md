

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Функции вывода на печать ](print_docum_fncts.md) ksPrintPreviewWindow - Открыть окно предварительного просмотра документа перед печатью | Scroll [ [ [ ](ksprintkompasdocument.md "К следующему разделу")](print_docum_fncts.md "На уровень выше")](print_docum_fncts.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksprintpreviewwindow_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksPrintPreviewWindow](kompasobject_ksprintpreviewwindow.md).

Синтаксис:

int ksPrintPreviewWindow (reference docsArr, int inquiry);

Входные параметры:

| docsArr | \- массив типа CHAR_STR_ARR или CHAR_STR_ARR_W полных имен документов, которые нужно распечатать, |
| --- | --- |
| inquiry | \- признак запроса документов: 1 - если docsArr = NULL или массив пуст, запросить документы у пользователя, 0 - показать документы без запроса. |
  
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