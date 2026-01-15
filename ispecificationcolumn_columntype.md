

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumn ](ispecificationcolumn.md) > [ISpecificationColumn - свойства ](ispecificationcolumn_props.md) ColumnType - Тип колонки | Scroll [ [ [ ](ispecificationcolumn_columntypenumber.md "К следующему разделу")](ispecificationcolumn_props.md "На уровень выше")](ispecificationcolumn_columnname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumn.md)

Тип данных: из перечисления [ksSpecificationColumnTypeEnum](ksspecificationcolumntypeenum.md)

Синтаксис Automation:

| ColumnType = iObject.ColumnType | Получить свойство ([* ](1.md)) |
| --- | --- |
| ColumnType = iObject.GetColumnType() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ColumnType( &ColumnType ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Тип колонки определяет, какая именно информация будет храниться в этой колонке (независимо от ее названия). Тип колонки используется при автоматическом выполнении различных операций. Например:

•если тип колонки - ПОЗИЦИЯ (ksSColumnPosition), то именно в эту колонку будут заноситься номера позиций при их автоматическом перерасчете;

•если тип колонки - ЗОНА (ksSColumnZone), то именно в эту колонку будут попадать номера зон;

•если тип колонки - ФОРМАТ (ksSColumnFormat), то в нее будут переноситься обозначения форматов из штампов чертежей деталей.

При перерождении спецификации в спецификацию другого стиля (например, простой спецификации в групповую) колонки превращаются в колонки такого же типа (если он есть в стиле той спецификации, в которую перерождается исходная).

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |