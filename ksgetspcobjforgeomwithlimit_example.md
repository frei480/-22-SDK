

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


| » Нет разделов более высокого уровня « ksGetSpcObjForGeomWithLimit - пример использования | Scroll |
| --- | --- |
  
reference pObj;

RequestInfo info;

double x, y;

memset (&info, 0, sizeof(info));

info.prompt = "Укажите макроэлемент болт";

reference g;

int j = Cursor (&info, &x ,&y, 0);

if (j)

{

if (ExistObj(pObj = FindObj(x, y, 1e6)) && GetObjParam(pObj, 0, 0, 0) == MACRO_OBJ )

{

//найдем объект спецификации по заданной геометрии

reference spcObj = ::ksGetSpcObjForGeomWithLimit ("graphic.lyt", //имя

//библиотеки стилей

1, //номер

//стиля спецификации

pObj ,

0, //присланная

//геометрия входит

// в объект спецификации

1, //-первый объект

25, //номер раздела

313277777065.0);

if (spcObj)

{

char buf[TEXT_LENGTH];

//получим наименование объекта спецификации

ksGetSpcObjectColumnText (spcObj, //объект спецификации

SPC_CLM_NAME , //тип колонки

1, //номер колонки данного типа

1, //номер блока

buf, //указатель

TEXT_LENGTH); //длина строки s

Message(buf);

}

else

Error("Это не объект спецификации Болт");

}

else

Error("Это не макроэлемент");

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |