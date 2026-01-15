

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Таблицы отчетов ](ba1858294.md) > [Интерфейс IReportStyle ](ireportstyle.md) > [IReportStyle - методы ](ireportstyle_methods.md) AddColumn - Добавить колонку | Scroll [ [ [ ](ireportstyle_clear.md "К следующему разделу")](ireportstyle_methods.md "На уровень выше")](ireportstyle_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ireportstyle.md)

Синтаксис Automation:

LPDISPATCH AddColumn( long IndexAt, BSTR Name, IProperty * Property );

Синтаксис COM:

HRESULT AddColumn( long IndexAt, BSTR Name, IProperty * Property, IReportStyleColumn ** Result );

Возвращаемое значение:

|  | \- указатель на интерфейс колонки стиля. |
| --- | --- |
  
Входные параметры:

| IndexAt | \- индекс добавляемой колонки, |
| --- | --- |
| Name | \- имя колонки, |
| Property | \- указатель на интерфейс свойства, которое будет отображаться в колонке. Можно передать NULL. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |