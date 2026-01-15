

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Работа с макроэлементами и библиотечными макроэлементами ](cm1919792.md) > [Функции работы с макроэлементами и библиотечными макроэлементами ](lib_macro_object_def.md) ksSetMacroPlacementEx - Установить точку привязки и угол поворота макроэлемента | Scroll [ [ [ ](kssetmacrowaitdblclickedit.md "К следующему разделу")](lib_macro_object_def.md "На уровень выше")](kssetmacroparamw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksSetMacroPlacementEx](ksdocument2d_kssetmacroplacementex.md).

Синтаксис:

int ksSetMacroPlacementEx( reference macro,

double x,

double y,

double angl,

int relative,

unsigned char mirrorSymmetry );

Входные параметры:

| macro | \- указатель на макроэлемент (0 - редактируемый макроэлемент), |
| --- | --- |
| x, y | \- точка начала координат макроэлемента, |
| angl | \- угол поворота оcи X, |
| relative | \- признак системы координат: 1 - координаты и угол заданы в СК макроэлемента, 0 - в СК вида, |
| mirrorSymmetry | \- флаг зеркальной симметрии объекта. |
  
Возвращаемое значение:

| 1 | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Смотрите также:

1\. Функции [GetMacroPlacement](getmacroplacement.md), [ksGetMacroPlacement](ksgetmacroplacement.md).

2\. [Рекомендации ](mirrored_macro.md)по обеспечению корректного редактирования библиотекой макроэлементов, геометрия которых зеркально отражена относительно исходного ее построения.

Примечание:

Функция позволяет установить СК макроэлемента либо в СК вида, либо смещением относительно СК макроэлемента.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |