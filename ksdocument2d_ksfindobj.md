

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) ksFindObj - Найти ближайший к заданной точке объект вида | Scroll [ [ [ ](ksdocument2d_ksgetcursorposition.md "К следующему разделу")](ksdocument2d_methods.md "На уровень выше")](ksdocument2d_ksdrawkompasgroup.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [FindObj](findobj.md).

Синтаксис Automation:

long ksFindObj (double x, double y, double limit);

Входные параметры:

| x, y | \- координаты точки, |
| --- | --- |
| limit | \- размер стороны квадрата-"ловушки" с центром в указанной точке. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Зона поиска - квадрат с указанной стороной и центром.

2\. Если значение limit равно MAXDOUBLE, выполняется поиск ближайшего к указанной точке объекта без ограничения зоны поиска.

3\. Метод ksFindObj можно использовать для поиска объектов внутри макроэлемента.

4\. Для этого макроэлемент должен быть открыт на редактирование функцией [ksDocument2D::ksOpenMacro](ksdocument2d_ksopenmacro.md).

Пример:

doc2D.ksOpenMacro(obj);

long obj_i=doc2D.ksFindObj(xn, xn, AXIS_FIND_SENS);

if( doc2D.ksExistObj(obj_i) )

doc2D.ksLightObj(obj_i, 1);

doc2D.ksEndObj();

При этом, если для макроэлемента задана система координат (см. [ksDocument2D::ksPlacement](ksdocument2d_ksplacement.md)), то координаты в ksFindObj должны передаваться в этой системе координат.

Пересчитать координаты в систему координат макроэлемента можно через функцию [ksDocument2D::ksPointIntoMtr](ksdocument2d_kspointintomtr.md). Для этого нужно функцией [ksDocument2D::ksMtr](ksdocument2d_ksmtr.md) создать матрицу преобразования координат.

Пример:

doc2D.ksMtr(xp, yp, ang, 1, 1);

doc2D.ksPointIntoMtr(x, y, &xn, &yn);

doc2D.ksEndMtr();

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |