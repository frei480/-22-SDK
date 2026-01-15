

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


| » Нет разделов более высокого уровня « ksGetSpcDocumentPagesCount - пример использования | Scroll |
| --- | --- |
  
//функция для декомпозирования текущей спецификации и помещения ее во фрагмент

//найдем текущий документ спецификацию

reference iDoc = CreateIterator (SPC_DOCUMENT_OBJ , 0);

if (iDoc)

{

reference pDoc = MoveIterator (iDoc, 'F');

if (pDoc)

{

do

{

int state;

if (GetObjParam (pDoc, &state, sizeof (state), DOCUMENT_STATE)

&& state == stACTIVE)

break;

pDoc = MoveIterator(iDoc, 'N');

}

while (pDoc);

}

DeleteIterator(iDoc); //указатель на итератор

if (pDoc)

{

//найдем количество листов спецификации

int pageCount = ksGetSpcDocumentPagesCount (pDoc);

//найдем габариты одного листа спецификации

RectParam spcGabarit;

GetObjGabaritRect (pDoc, &spcGabarit);

//создадим фрагмент

DocumentParam doc;

memset (&doc, 0, sizeof (doc));

doc.regim = 0;

doc.type = 3;

CreateDocument (&doc);

for (int i = 0; i < pageCount; i)

{

//получили временную группу i-го листа спецификации

reference group = DecomposeObj (pDoc, //указатель на объект

0, //уровень разбиения:

//отрезки,дуги,тексты,точки;

0.4, //стрелка прогиба

uint8(i1));// 0 - разбиение объекта

// в СК вида,

// 1- в СК листа

if (group)

{

int column=i%3;

double x = (spcGabarit.pTop.x-spcGabarit.pBot.x 5)*column;

int row = i/3;

double y = (spcGabarit.pTop.y-spcGabarit.pBot.y 5)*row;

//сдвинули группу

MoveObj (group, x, -y);

//поставили в модель

StoreTmpGroup (group); //указатель группы

ClearGroup (group);

DeleteObj(group);

}

}

char buf[128];

sprintf (buf, "Преобразовано %d листов СП", pageCount);

Message (buf);

}

else

Error("Спецификация должна быть текущей");

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |