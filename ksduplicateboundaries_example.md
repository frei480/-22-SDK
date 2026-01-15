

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


| » Нет разделов более высокого уровня « ksDuplicateBoundaries - пример использования | Scroll |
| --- | --- |
  
reference pObj;

RequestInfo info;

double x, y;

memset (&info, 0, sizeof (info));

info.prompt = "Укажите штриховку или заливку";

int j = Cursor(&info, &x ,&y, 0);

if (j) {

if(ExistObj(pObj = FindObj(x, y, 1e6))) {

int objType = GetObjParam(pObj, 0, 0, 0);

if (objType == HATCH_OBJ || objType == COLORFILL_OBJ) {

Phantom phantom; // ltdefine.h

memset(&phantom, 0, sizeof(phantom));

//в фантом положим копию границы

phantom.type1.gr = ksDuplicateBoundaries( pObj);

phantom.phType = 1; //сдвиг группы

phantom.type1.scale = 1; //сдвиг группы

info.prompt = "Укажите точку привязки границы";

j = Cursor(&info, &x ,&y, &phantom);

if (j) {

MoveObj(phantom.type1.gr, x, y); //смещаем группу в новый центр

StoreTmpGroup(phantom.type1.gr); //временную группу делаем постоянной

ClearGroup(phantom.type1.gr);

DeleteObj(phantom.type1.gr);

}

}

else

Error("Объект должен быть штриховкой или заливкой");

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |