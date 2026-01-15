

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumnStyle ](ispecificationcolumnstyle.md) > [ISpecificationColumnStyle - свойства ](ispecificationcolumnstyle_props.md) UseForSectionTitle - Использовать колонку для вывода имени раздела | Scroll [ [ [ ](ispecificationcolumnstyle_usein3d.md "К следующему разделу")](ispecificationcolumnstyle_props.md "На уровень выше")](ispecificationcolumnstyle_textdown.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumnstyle.md)

Тип данных: BOOL

Синтаксис Automation:

| UseForSectionTitle = iObject.UseForSectionTitle | Получить свойство ([* ](1.md)) |
| --- | --- |
| UseForSectionTitle = iObject.GetUseForSectionTitle() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_UseForSectionTitle (&UseForSectionTitle) | Получить свойство |
| --- | --- |
  
Значения свойства:

| TRUE | \- в колонке будут располагаться заголовки разделов спецификации, |
| --- | --- |
| FALSE | \- колонка будет пустой для объектов спецификации "Имя раздела". |
  
Примечание:

1\. В стандартных спецификациях заголовки разделов обычно располагаются в колонке Наименование. Значение этого свойства TRUE - может быть только для одной колонки спецификации. Если у всех колонок значение этого свойства FALSE, заголовки разделов показываться не будут (даже при включении в настройке разделов опции Показывать заголовки разделов).

2\. Используется только для основных колонок спецификации.

3\. Используется только для колонок, полученных у стиля спецификации [ISpecificationStyle](ispecificationstyle.md).

4\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |