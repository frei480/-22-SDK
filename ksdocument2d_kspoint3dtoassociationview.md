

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) ksPoint3DToAssociationView - Преобразовать координаты 3D точки в координаты ассоциативного вида | Scroll [ [ [ ](ksdocument2d_kspolylinebyparam.md "К следующему разделу")](ksdocument2d_methods.md "На уровень выше")](ksdocument2d_kspointintomtr.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksPoint3DToAssociationView](kspoint3dtoassociationview.md).

Синтаксис Automation:

BOOL ksPoint3DToAssociationView (long view,

double x3D, double y3D, double z3D,

double * x2D, double * y2D );

Входные параметры:

| view | \- указатель на ассоциативный вид, |
| --- | --- |
| x3D, y3D, z3D | \- координаты 3D точки. |
  
Выходные параметры:

| x2D, y2D | \- координаты 3D точки в ассоциативном виде. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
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