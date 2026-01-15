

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumnStyle ](ispecificationcolumnstyle.md) > [ISpecificationColumnStyle - свойства ](ispecificationcolumnstyle_props.md) UseIn3D - Используется в модели | Scroll [ [ [ ](ispecificationcolumnstyle_valuetype.md "К следующему разделу")](ispecificationcolumnstyle_props.md "На уровень выше")](ispecificationcolumnstyle_useforsectiontitle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumnstyle.md)

Тип данных: BOOL

Синтаксис Automation:

| UseIn3D = iObject.UseIn3D | Получить свойство ([* ](1.md)) |
| --- | --- |
| UseIn3D = iObject.GetUseIn3D() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_UseIn3D (&UseIn3D) | Получить свойство |
| --- | --- |
  
Значения свойства:

| TRUE | \- в колонку можно было вводить данные при формировании объектов спецификации в документе-модели, |
| --- | --- |
| FALSE | \- заполнение колонки в объектах спецификации модели невозможно. |
  
Примечание:

1\. Свойство позволяет настроить стиль спецификации так, чтобы в документах-моделях формировались частично заполненные объекты спецификации. Это позволяет избежать конфликтов взаимодействия документа-модели со спецификацией и чертежом.

2\. Используется только для колонок, полученных у стиля спецификации [ISpecificationStyle](ispecificationstyle.md).

3\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |