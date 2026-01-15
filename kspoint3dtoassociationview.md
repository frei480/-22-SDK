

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с видами ](cm1826821.md) > [Функции работы с видами ](views_fncts_common.md) ksPoint3DToAssociationView - Преобразовать координаты 3D точки в координаты ассоциативного вида | Scroll [ [ [ ](newviewnumber.md "К следующему разделу")](views_fncts_common.md "На уровень выше")](ksgetqualitynames.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksPoint3DToAssociationView](ksdocument2d_kspoint3dtoassociationview.md).

Синтаксис:

int ksPoint3DToAssociationView (reference view,

double x3D, double y3D, double z3D,

double * x2D, double * y2D);

Входные параметры:

| view | \- указатель на ассоциативный вид, |
| --- | --- |
| x3D, y3D, z3D | \- координаты 3D точки. |
  
Выходные параметры:

| x2D, y2D | \- координаты 3D точки в ассоциативном виде. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если указатель на вид не задан (view = 0), то функция будет выполняться для текущего вида.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |