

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


| » Нет разделов более высокого уровня « ksSetToleranceColumnText - пример использования | Scroll |
| --- | --- |
  
// редактирование допуска формы

reference pObj;

RequestInfo info;

double x, y;

memset(&info, 0, sizeof(info));

info.prompt = "Укажите допуск формы";

int j = Cursor(&info, &x ,&y, 0);

if (j)

{

if (ExistObj(pObj = FindObj (x,y, 1000000.)))

{

//узнаем тип объекта

int type =GetObjParam (pObj,0,0,0); //указатель на графический объект

if (type == TOLERANCE_OBJ)

{

unsigned int numb;

//открыть допуск формы для редактирования

ksOpenTolerance(pObj);

TextLineParam linePar;

//в цикле будем брать все существующие ячейки

while (ksGetToleranceColumnText(&numb, &linePar)!=0)

{

TextItemParam itemPar;

for (int j=0; j< GetArrayCount(linePar.pTextItem); j++)

{

GetArrayItem (linePar.pTextItem, j, &itemPar,

sizeof (TextItemParam));

if (strlen (itemPar.s))

{

strcat (itemPar.s, "!!!");

SetArrayItem (linePar.pTextItem,

j, &itemPar,

sizeof(TextItemParam));

}

}

ksSetToleranceColumnText(numb, &linePar);

}

EndObj(); //закрыли объект "допуск формы"

}

else

Error ("Указанный объект - не допуск формы");

}

else

Error("нет объекта");

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |