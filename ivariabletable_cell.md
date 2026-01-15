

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Переменные ](ba1859837.md) > [Интерфейс IVariableTable ](ivariabletable.md) > [IVariableTable - свойства ](ivariabletable_props.md) Cell - Значение в ячейке таблицы переменных | Scroll [ [ [ ](ivariabletable_columnscount.md "К следующему разделу")](ivariabletable_props.md "На уровень выше")](ivariabletable_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ivariabletable.md)

Тип данных: double.

Синтаксис Automation:

| Cell = iObject.Cell (rIndex,cIndex) | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Cell (rIndex,cIndex) = Cell | Установить свойство ([* ](1.md)) |
| Cell = iObject.GetCell (rIndex,cIndex) | Получить свойство ([**](2.md)) |
| iObject.SetCell (rIndex,cIndex,Cell) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Cell(rIndex,cIndex,&Cell) | Получить свойство |
| --- | --- |
| iObject->put_Cell (rIndex,cIndex,Cell) | Установить свойство |
  
Входные параметры:

| long rIndex | \- индекс строки таблицы переменных, |
| --- | --- |
| long cIndex | \- индекс колонки таблицы переменных. |
  
Примечание:

Установка свойства доступна только для верхнего компонента.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |