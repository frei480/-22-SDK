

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


| » Нет разделов более высокого уровня « ksGetCurvePerpendicular, ksPointsOnCurve - пример использования | Scroll |
| --- | --- |
  
//равномерное размещение точек и перпендикуляров к ним на кривой

reference pObj;

int count = 10;

RequestInfo info;

double x, y;

memset (&info, 0, sizeof (info));

info.prompt = "Укажите кривую";

int j = Cursor (&info, &x ,&y, 0);

if (j)

{

if (ExistObj(pObj = FindObj(x, y, 1e6)))

{

//узнаем тип объекта

int type = GetObjParam (pObj, 0, 0, 0); //указатель на графический объект

if (type == CIRCLE_OBJ || //окружность

type == ARC_OBJ || //дуга

type == NURBS_OBJ || //nurbs

type == LINESEG_OBJ || //отрезок

type == BEZIER_OBJ || //bezier

type == CONTOUR_OBJ || //контур

type == POLYLINE_OBJ || //полилиния

type == ELLIPSE_OBJ || //эллипс

type == ELLIPSE_ARC_OBJ || //дуга эллипса

type == RECTANGLE_OBJ || //прямоугольник

type == REGULARPOLYGON_OBJ) //многоугольник

{

//получим массив точек

reference pointArr = ksPointsOnCurve (pObj, //указатель на кривую

count); //количество точек

if (pointArr)

{

for (uint i = 0; i < count; i)

{

//в цикле получим все точки на кривой

MathPointParam par;

if (GetArrayItem (pointArr, // указатель на массив

i, // индекс в массиве

// (нумерация начинается с 0)

&par, // указатель на структуру элемента

sizeof (MathPointParam)))

// размер структуры элемента

{

//построим точку

Point (par.x, par.y, 0);

//найдем перпендикуляр к кривой в точке

double angl = ksGetCurvePerpendicular(pObj, par.x, par.y);

//построим перпендикуляр (отрезок длиной 10 мм)

double x1 = par.x, y1 = par.y, x2 = par.x, y2 = par.y;

MovePoint ( &x1, &y1, angl, 5);

MovePoint ( &x2, &y2, angl180, 5);

LineSeg (x1, y1, x2, y2, 2);

}

else

MessageBoxResult (); //ошибка доступа к объекту массива

}

}

else

MessageBoxResult (); //ошибка

}

else

Error ("Выбранный объект - не кривая");

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |