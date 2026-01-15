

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) GetAdvancedColor - Возвращает параметры цвета и визуальных свойств компонента | Scroll [ [ [ ](kspart_getcountobj.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_entitycollection.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис Automation:

BOOL GetAdvancedColor (long* color,

double* ambient,

double* diffuse,

double* specularity,

double* shininess,

double* transparency,

double* emission);

Синтаксис COM:

BOOL GetAdvancedColor (COLORREF* color,

double* ambient,

double* diffuse,

double* specularity,

double* shininess,

double* transparency,

double* emission);

Выходные параметры:

| color | \- цвет, |
| --- | --- |
| ambient | \- [общий свет](ambient.md), |
| diffuse | \- [диффузия](diffuse.md), |
| specularity | \- [зеркальность](specular.md), |
| shininess | \- [блеск](shininess.md), |
| transparency | \- [прозрачность](transparency.md), |
| emission | \- [излучение](emission.md). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |