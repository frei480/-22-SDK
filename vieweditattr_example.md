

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


| » Нет разделов более высокого уровня « ViewEditAttr - Пример использования | Scroll |
| --- | --- |
  
void ViewEditAttr_Example (void) {

// поиск объектов по значению атрибута

double x, y;

//найдем объект

int j;

reference pObj;

RequestInfo info;

memset(&info, 0, sizeof(info));

info.prompt = "Укажите объект";

do {

j = Cursor(&info, &x ,&y, 0, 0);

if (j) {

if(ExistObj(pObj = FindObj(x, y, MAXDOUBLE))){

//создадим итератор для движения по атрибутам с ключом 10

reference iter = CreateAttrIterator(pObj, 10, 0,0,0,0);

LightObj(pObj, 1); //подсветили объект

// позиционировались на первый атрибут

reference pAttr = MoveAttrIterator( iter, 'F', 0);

if (pAttr) {

do {

// выдать параметры атрибута

ViewEditAttr (pAttr, 1, 0);

// на следующий атрибут

pAttr = MoveAttrIterator( iter, 'N', 0);

} while(pAttr);

}

LightObj(pObj, 0); //выключим подсветку

DeleteIterator(iter);

}

}

}while(j);

}; /* ViewEditAttr */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |