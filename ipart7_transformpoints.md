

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - методы ](ipart7_methods.md) TransformPoints - Перевод координат точек присланной детали Part1 в систему координат детали | Scroll [ [ [ ](ipart7_getsummmatrix.md "К следующему разделу")](ipart7_methods.md "На уровень выше")](ipart7_transformpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

Синтаксис Automation:

BOOL TransformPoints( VARIANT * Points, IPart7 * Part1 );

Синтаксис COM:

HRESULT TransformPoints( VARIANT * Points, IPart7 * Part1, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Points | -массив SAFEARRAY координат точек в системе координат детали Part1, |
| --- | --- |
| Part1 | \- указатель на интерфейс детали в системе координат которой заданы точки. |
  
Выходные параметры:

| Points | \- массив SAFEARRAY координат точек в системе координат детали. |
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