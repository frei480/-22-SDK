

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Переменные ](ba1859837.md) > [Интерфейс IVariableTable ](ivariabletable.md) > [IVariableTable - методы ](ivariabletable_methods.md) AddColumn - Добавить колонку в таблицу переменных | Scroll [ [ [ ](ivariabletable_addrow.md "К следующему разделу")](ivariabletable_methods.md "На уровень выше")](ivariabletable_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ivariabletable.md)

Синтаксис Automation:

long AddColumn (LPCTSTR VarName);

Синтаксис COM:

HRESULT AddColumn (BSTR VarName, long * ColumnIndex);

Входные параметры:

| VarName | \- имя добавляемой переменной. |
| --- | --- |
  
Возвращаемое значение:

| ColumnIndex - индекс добавленной колонки в таблице переменных | \- в случае успеха, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Примечание:

1\. Метод доступен только для верхнего компонента.

2\. Если компонент не имел таблицы переменных, она создается.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |