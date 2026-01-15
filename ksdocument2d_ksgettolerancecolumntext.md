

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Работа с таблицей и с допуском формы ](bt1731193.md) ksGetToleranceColumnText - Получить текст ячейки | Scroll [ [ [ ](ksdocument2d_ksopentable.md "К следующему разделу")](bt1731193.md "На уровень выше")](ksdocument2d_ksgettableitemscount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksGetToleranceColumnText](ksgettolerancecolumntext.md).

Синтаксис Automation:

long ksGetToleranceColumnText (long* numb, LPDISPATCH par);

Выходные параметры:

| numb | \- номер ячейки, |
| --- | --- |
| par | \- указатель на интерфейс параметров строки текста [ksTextLineParam](kstextlineparam.md). |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Функция используется в режиме редактирования допуска формы.

Нумерация ячеек начинается с единицы.

Если не определен номер ячейки с помощью функции [ksDocument2D::ksColumnNumber](ksdocument2d_kscolumnnumber.md) , метод начинает работу с первой ячейки.

После выполнения метода происходит смещение на следующую ячейку.

Если par=NULL, все графы пройдены.

После использования массив par->pTextItem желательно удалить.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |