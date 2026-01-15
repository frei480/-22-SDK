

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Допуск формы и расположения поверхностей ](ch1724533.md) > [Интерфейс ksToleranceBranch ](kstolerancebranch.md) > [ksToleranceBranch - методы ](kstolerancebranch_methods.md) GetpMathPoint - Получить указатель на интерфейс динамического массив точек "опоры" ksDynamicArray типа POINT_ARR | Scroll [ [ [ ](kstolerancebranch_init.md "К следующему разделу")](kstolerancebranch_methods.md "На уровень выше")](kstolerancebranch_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kstolerancebranch.md)

Синтаксис Automation:

LPDISPATCH GetpMathPoint();

Возвращаемое значение:

|  | \- указатель на интерфейс динамического массива математических точек [ksDynamicArray](ksdynamicarray.md) типа POINT_ARR. |
| --- | --- |
  
Примечание:

Массив точек опоры состоит из начальной точки, принадлежащей таблице (ее в массив помещать не нужно, т.к. она определена свойством [tCorner](kstolerancebranch_tcorner.md)), точек излома (они могут отсутствовать) и конечной точки "опоры", указывающей на объект.

Смотрите также: [ksMathPointParam](ksmathpointparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |