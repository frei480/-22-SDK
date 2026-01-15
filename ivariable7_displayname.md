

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Переменные ](ba1859837.md) > [Интерфейс IVariable7 ](ivariable7.md) > [IVariable7 - свойства ](ivariable7_props.md) DisplayName - Отображаемое имя переменной | Scroll [ [ [ ](ivariable7_expression.md "К следующему разделу")](ivariable7_props.md "На уровень выше")](ivariable7_deviationtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ivariable7.md)

Тип данных: BSTR

Синтаксис Automation:

| DisplayName = Object.DisplayName | Получить свойство ([* ](1.md)) |
| --- | --- |
| DisplayName = Object.GetDisplayName() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_DisplayName( &DisplayName ) | Получить свойство |
| --- | --- |
  
Свойство позволяет получить отображаемое имя переменной.

Примечание:

Свойство доступно только для чтения.

Отображаемое имя переменной может отличаться от имени переменной [IVariable7::Name](ivariable7_name.md) для внешних переменных вставки детали в сборку.

К имени переменной из источника добавляется префикс, равный имени переменной «исключить из расчета».

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |