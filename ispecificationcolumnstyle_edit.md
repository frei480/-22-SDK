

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumnStyle ](ispecificationcolumnstyle.md) > [ISpecificationColumnStyle - свойства ](ispecificationcolumnstyle_props.md) Edit - Редактируемая колонка в данном разделе | Scroll [ [ [ ](ispecificationcolumnstyle_maxvalue.md "К следующему разделу")](ispecificationcolumnstyle_props.md "На уровень выше")](ispecificationcolumnstyle_columntype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumnstyle.md)

Тип данных: BOOL

Синтаксис Automation:

| Edit = iObject.Edit | Получить свойство ([* ](1.md)) |
| --- | --- |
| Edit = iObject.GetEdit() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Edit (&Edit) | Получить свойство |
| --- | --- |
  
Значения свойства:

| TRUE | \- в колонку можно вводить данные, |
| --- | --- |
| FALSE | \- заполнение колонки в настраиваемом разделе запрещено. |
  
Примечание:

1\. Используется только для колонок, полученных у стиля раздела спецификации [ISpecificationSectionStyle](ispecificationsectionstyle.md)..

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |