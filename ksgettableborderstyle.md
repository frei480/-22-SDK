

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с таблицей ](table_toler_fncts_common.md) ksGetTableBorderStyle - Получить стиль границы ячейки | Scroll [ [ [ ](ksgettablecolumntext.md "К следующему разделу")](table_toler_fncts_common.md "На уровень выше")](ksgetpointontolerancetable.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](rab_with_tab_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetTableBorderStyle](ksdocument2d_ksgettableborderstyle.md).

Синтаксис:

int ksGetTableBorderStyle (unsigned int index, unsigned char typeBorder);

Входные параметры:

| index | \- номер ячейки, |
| --- | --- |
| typeBorder | \- тип границы: 0 - левая, 1 - правая, 2 - верхняя, 3 - нижняя. |
  
Возвращаемое значение:

| \- стиль линии границы: 0 - невидимая, 1 - основная, 2 - тонкая, 7 - утолщенная. | \- в случае успешного завершения, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Примечание:

1\. Нумерация ячеек начинается с 1.

2\. Функция используется в режиме редактирования таблицы или допуска формы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |