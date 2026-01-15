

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumnStyle ](ispecificationcolumnstyle.md) > [ISpecificationColumnStyle - свойства ](ispecificationcolumnstyle_props.md) MultiplyToCount - При расчете суммы домножать на количество | Scroll [ [ [ ](ispecificationcolumnstyle_name.md "К следующему разделу")](ispecificationcolumnstyle_props.md "На уровень выше")](ispecificationcolumnstyle_minvalue.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumnstyle.md)

Тип данных: BOOL

Синтаксис Automation:

| MultiplyToCount = iObject.MultiplyToCount | Получить свойство ([* ](1.md)) |
| --- | --- |
| MultiplyToCount = iObject.GetMultiplyToCount() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_MultiplyToCount (&MultiplyToCount) | Получить свойство |
| --- | --- |
  
Значения свойства:

| TRUE | \- перед сложением значение в колонке должно быть умножено на число в колонке "Количество", |
| --- | --- |
| FALSE | \- складывать без изменений. |
  
Примечание:

1\. Используется только для колонок со значением типа Вещественный или Целый (см. [ValueType](ispecificationcolumnstyle_valuetype.md)), если [ISpecificationColumnStyle::CalculateSum](ispecificationcolumnstyle_calculatesum.md) равно TRUE.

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