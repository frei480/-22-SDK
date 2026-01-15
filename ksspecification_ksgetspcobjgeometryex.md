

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksGetSpcObjGeometryEx - Получить деталь или подсборку, подключенную к объекту спецификации | Scroll [ [ [ ](ksspecification_ksgetspcobject.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_ksgetspcobjgeometry.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksGetSpcObjGeometryEx](ksgetspcobjgeometryex.md).

Синтаксис Automation:

long ksGetSpcObjGeometryEx (long spcObj, long geomMode);

Входные параметры:

| spcObj | \- указатель на объект спецификации, |
| --- | --- |
| geomMode | 0 - только геометрия; 1 - только линии выноски; 2 - геометрия и линии выноски. |
  
Возвращаемое значение:

| указатель на группу | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае, если геометрия не подключена или в случае ошибки. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |