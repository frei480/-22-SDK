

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Работа с таблицей и с допуском формы ](bt1731193.md) ksSetTableBorderStyle - Изменить стиль границы ячейки | Scroll [ [ [ ](ksdocument2d_kssettolerancecolumntext.md "К следующему разделу")](bt1731193.md "На уровень выше")](ksdocument2d_ksrebuildtablevirtualgrid.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksSetTableBorderStyle](kssettableborderstyle.md).

Синтаксис Automation:

long ksSetTableBorderStyle (long index,

short typeBorder,

long style);

Входные параметры:

| index | \- номер ячейки, |
| --- | --- |
| typeBorder | \- тип границы: 0 - левая, 1 - правая, 2 - верхняя, 3 - нижняя, |
| style | \- стиль линии границы: 0 - невидимая, 1 - основная, 2 - тонкая, 7 - утолщенная. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Нумерация ячеек начинается с 1.

Функция используется в режиме редактирования таблицы или допуска формы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |