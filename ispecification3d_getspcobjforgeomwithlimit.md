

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ISpecification3D ](ispecification3d.md) > [ISpecification3D - методы ](ispecification3d_methods.md) GetSpcObjForGeomWithLimit - Получить указатель на объект спецификации, подключенный к трехмерному компоненту (детали или подсборке) с ограничениями по номеру раздела и типу атрибута | Scroll [ [ [ ](ispecification3d_spcincludepart.md "К следующему разделу")](ispecification3d_methods.md "На уровень выше")](ispecification3d_d3getspcobjgeometry.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecification3d.md)

Синтаксис COM:

long GetSpcObjForGeomWithLimit (LPOLESTR nameLib,

long numb,

LPPART part,

short first,

short section,

double attrTypeNumb);

Входные параметры:

| nameLib | \- имя библиотеки стилей спецификации, |
| --- | --- |
| numb | \- номер стиля спецификации в библиотеке, |
| part | \- указатель на интерфейс добавляемого компонента [IPart](kspart.md), |
| first | \- 1 -первый объект, 0 - следующий объект, |
| section | \- номер раздела, в котором нужно найти объект (0 - номер не ограничивается), |
| attrTypeNumb | \- номер типа атрибута, для которого нужно найти объект (0 - номер не ограничивается). |
  
Возвращаемое значение:

|  | \- указатель на объект спецификации. |
| --- | --- |
  
Синтаксис Automation:

[D3GetSpcObjForGeomWithLimit](ksspecification_d3getspcobjforgeomwithlimit.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |