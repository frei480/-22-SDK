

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Размеры и технологические обозначения ](bt1730488.md) ksTolerance - Проставить допуск формы | Scroll [ [ [ ](ksdocument2d_ksviewpointer.md "К следующему разделу")](bt1730488.md "На уровень выше")](ksdocument2d_ksrough.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [Tolerance](tolerance.md).

Синтаксис Automation:

long ksTolerance (LPDISPATCH par);

Входной параметр:

| par | \- указатель на интерфейс допуска формы [ksToleranceParam](kstoleranceparam.md). |
| --- | --- |
  
Возвращаемое значение:

| указатель на допуск формы | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Операторы [ksDocument2D::ksColumnNumber](ksdocument2d_kscolumnnumber.md) и [ksDocument2D::ksTextLine](ksdocument2d_kstextline.md), вводимые между операторами [ksDocument2D::ksTolerance ](ksdocument2d_kstolerance.md)и [ksDocument2D::ksEndObj](ksdocument2d_ksendobj.md), принадлежат допуску формы.

ksColumnNumber определяет номер ячейки, куда помещать текст. Вначале считается, что допуск формы имеет таблицу из 10 колонок и 10 строк. Каждая ячейка таблицы имеет свой номер. Нумерация идет слева направо и сверху вниз.

По завершении создания объекта таблица форматируется, и лишние ячейки удаляются. ksEndObj возвращает указатель на допуск формы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |