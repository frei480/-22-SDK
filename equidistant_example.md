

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


| » Нет разделов более высокого уровня « Equidistant - Пример использования | Scroll |
| --- | --- |
  
reference pContour;

RequestInfo info;

//обнулить структуру info;

memset (&info, 0, sizeof(info));

double x, y;

info.prompt = "Укажите контур";

int j = Cursor (&info, &x ,&y, 0);

if (j)

{

if (ExistObj (pContour = FindObj (x, y, 1e6)) &&

GetObjParam (pContour, 0, 0, 0) == CONTOUR_OBJ) {

//если нашли объект и этот объект - контур, строим эквидистанту

EquidistantParam equidParam;

//обнулить структуру info;

memset(&equidParam, 0, sizeof(equidParam));

equidParam.geoObj = pContour; // геометрический объект

//-базовая кривая эквидистанты

equidParam.side = 0 ; // признак, с какой стороны строить эквидистанту

equidParam.cutMode = 1; // тип обхода углов контура: 0-обход срезом, 1- обход дугой

equidParam.degState = 0; // флаг разрешения вырожденных сегментов эквидистанты:

// 0-вырожденные сегменты запрещены,

//1-вырожденные сегменты разрешены

equidParam.radRight = 1; // радиус эквидистанты справа по направлению кривой

equidParam.radLeft = 1; // радиус эквидистанты слева

equidParam.style = 1; // тип линии

for (int i = 0; i < 4; i++) {

equidParam.radRight += i;

equidParam.radLeft += i;

Equidistant(&equidParam); //параметры эквидистанты

}

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |