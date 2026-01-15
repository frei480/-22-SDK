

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksSetSpcObjectAttributeNumber - Установить номер атрибута объекта спецификации | Scroll [ [ [ ](ksspecification_kssetspcobjectcolumntext.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_kssetspcdescription.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksSetSpcObjectAttributeNumber](kssetspcobjectattributenumber.md).

Синтаксис Automation:

BOOL ksSetSpcObjectAttributeNumber (long spcObj, double attrNumber );

Входные параметры:

| spcObj | \- объект спецификации, |
| --- | --- |
| attrNumber | \- номер атрибута. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи.- в случае неудачи. |
  
Примечания:

Если spcObj = 0, то возвращается номер редактируемого в текущий момент объекта спецификации, т.е. внутри блока:

ksSpcObjectEdit(...); .

ksGetSpcObjectAttributeNumber(...);

ksSpcObjectEnd();

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |