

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Графические примитивы ](gr_primits_fncts_common.md) ksCreateViewObject - Создать объект, используя визуальный процесс | Scroll [ [ [ ](ksellipse.md "К следующему разделу")](gr_primits_fncts_common.md "На уровень выше")](ksconicarc.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kscreateviewobject_kseditviewobject_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksCreateViewObject](ksdocument2d_kscreateviewobject.md).

Синтаксис:

reference ksCreateViewObject (unsigned short int type);

Входной параметр:

| type | \- тип объекта (см. ltdefine.h LINESEG_OBJ...ORDINATEDIMENSION_OBJ). |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на созданный объект. |
| --- | --- |
  
Примечание:

Функция распространяется на все объекты вида, кроме:

| LAYER_OBJ | -слой, |
| --- | --- |
| CONTOUR_OBJ | -контур, |
| MACRO_OBJ | -нетипизированный макроэлемент, |
| FRAGMENT_OBJ | -вставной фрагмент, |
| ELLIPSE_ARC_OBJ | -дуга эллипса. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |