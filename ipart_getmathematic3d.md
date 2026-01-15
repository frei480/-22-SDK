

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) GetMathematic3D - Получить интерфейс математических измерений | Scroll [ [ [ ](kspart_getmeasurer.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_getmateconstraintobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис COM:

LPUNKNOWN GetMathematic3D( int type );

Входные параметры:

| type | \- тип запрашиваемого интерфейса, допустимыми значениями являются следующие: \- o3d_sTrackingPointsMeasurer, \- o3d_measurer. |
| --- | --- |
  
Возвращаемое значение:

| указатель на интерфейс IUnknown | \- в случае успеха, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание:

Метод позволяет получать интерфейс математических измерений по типу [Obj3dType](obj3dtype.md) в виде интерфейса IUnknown. Полученный интерфейс необходимо привести к интерфейсу, соответствующему типу type с помощью функции IUnknown::QeryInterface.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |