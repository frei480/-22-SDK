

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


| » Нет разделов более высокого уровня « GetReferenceDocumentPart пример использования | Scroll |
| --- | --- |
  
if (ksGetCurrentDocument (1)) // документ должен быть графическим

{

//получим указатель на технические требования

reference pTT = GetReferenceDocumentPart (1);

if (pTT)

{

TechnicalDemandParam par;

//получим параметры описания ТТ

GetObjParam (pTT, &par, sizeof (par), TECHNICAL_DEMAND_PAR);

char buf[128];

sprintf (buf, "число строк TT =%d",par.strCount);

Message (buf);

//открываем ТТ на редактирование

//(ТТ должны быть открыты, чтобы менять тексты)

OpenTechnicalDemand (par.pGab, //динамический массив

// листов технических требований или 0

par.style); //стиль текста для технических требований

// (если 0 - умолчательное значение)

//пройдемся по ТТ и получим текст

TextLineParam parLine;

for (int i = 0; i < par.strCount; i++)

{

//берем текущую строку

GetObjParam (pTT, &parLine,

sizeof (TextLineParam),

TT_FIRST_STR+i);

TextItemParam parItem;

for (int j=0, count1 = GetArrayCount(parLine.pTextItem); j < count1; j++)

{

//берем текущий компонент строки

GetArrayItem (parLine.pTextItem,

j, &parItem,

sizeof (TextItemParam));

strcat (parItem.s, "!!!");

//меняем текущий компонент строки

SetArrayItem (parLine.pTextItem,

j, &parItem,

sizeof (TextItemParam));

Message (parItem.s);

}

//меняем текущую строку

SetObjParam (pTT, &parLine,

sizeof (TextLineParam),

TT_FIRST_STR+i);

}

//закрываем ТТ

CloseTechnicalDemand ();

return;

}

}

Error ("Документ должен быть листом");

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |