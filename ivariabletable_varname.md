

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Переменные ](ba1859837.md) > [Интерфейс IVariableTable ](ivariabletable.md) > [IVariableTable - свойства ](ivariabletable_props.md) VarName - Имя переменной в колонке таблицы переменных | Scroll [ [ [ ](ivariabletable_varnames.md "К следующему разделу")](ivariabletable_props.md "На уровень выше")](ivariabletable_tablerow.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ivariabletable.md)

Тип данных: BSTR (строка)

Синтаксис Automation:

| Name = iObject.VarName (column) | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.VarName (column) = Name | Установить свойство ([* ](1.md)) |
| Name = iObject.GetVarName (column) | Получить свойство ([**](2.md)) |
| iObject.SetVarName (column, Name) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_VarName (column, &Name) | Получить свойство |
| --- | --- |
| iObject->put_VarName (column, Name) | Установить свойство |
  
Входные параметры:

| long column | \- индекс колонки таблицы переменных. |
| --- | --- |
  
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