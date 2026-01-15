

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IRegularPolygon ](iregularpolygon.md) > [IRegularPolygon - методы ](iregularpolygon_methods.md) GetCorner - Получить параметры скругления/усечения угла | Scroll [ [ [ ](iregularpolygon_setcorner.md "К следующему разделу")](iregularpolygon_methods.md "На уровень выше")](iregularpolygon_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iregularpolygon.md)

Синтаксис Automation:

BOOL GetCorner( long Index,

long * Type,

double * L1,

double * L2 );

Синтаксис COM:

HRESULT GetCorner( long Index,

ksCornerTypeEnum * Type,

double * L1,

double * L2,

BOOL* Result );

Входные параметры:

| Index | \- индекс угла. |
| --- | --- |
  
Выходные параметры:

| Type | \- тип угла из перечисления [ksCornerTypeEnum](kscornertypeenum.md), |
| --- | --- |
| L1 | \- длина фаски первого сегмента или радиус скругления, |
| L2 | \- длина фаски второго сегмента. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получить параметры скругления/усечения угла многоугольника.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |