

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) TransformPoints - Перевести координаты точек присланной детали part1 в систему координат детали | Scroll [ [ [ ](kspart_variablecollection.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_transformpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис Automation:

BOOL TransformPoints( VARIANT * points,

LPDISPATCH part1 );

Синтаксис COM:

BOOL TransformPoints( VARIANT * points,

LPPART part1 );

Входные параметры:

| points | \- массив SAFEARRAY координат точек, |
| --- | --- |
| part1 | \- указатель на интерфейс детали в системе координат которой заданы точки. |
  
Выходные параметры:

| points | \- массив SAFEARRAY координат точек. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Примечания:

1\. Значения координат изменяются непосредственно в присланном массиве SAFEARRAY.

2\. Тип варианта должен быть VT_ARRAY | VT_R8.

3\. Значения в массиве должны лежать в последовательности x1, y1, z1, x2, y2, z2 ... xn, yn, zn.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |