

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Навигация по графическому документу ](cm1745694.md) > [Функции навигации ](navigation_fncts.md) ksGetObjectsNameByType - Вернуть имя объекта по его типу. Множественное число | Scroll [ [ [ ](ksgetobjectsnamebytypew.md "К следующему разделу")](navigation_fncts.md "На уровень выше")](kssetlightobjtype.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetObjectsNameByType](ksdocument2d_ksgetobjectsnamebytypew.md).

Синтаксис:

int LIB_FUNC ksGetObjectsNameByType( int type, char * name, unsigned int bufLen );

Входные параметры:

| type | \- тип объекта из перечисления [DrawingObjectTypeEnum](drawingobjecttypeenum.md), |
| --- | --- |
| bufLen | \- размер буфера name в символах. |
  
Выходные параметры:

| name | \- Строковое имя типа объекта во множественном числе - отрезки, дуги и т.д, |
| --- | --- |
  
name - Строковое имя типа объекта во множественном числе - отрезки, дуги и т.д.

Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |