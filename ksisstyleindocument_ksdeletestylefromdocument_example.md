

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


| » Нет разделов более высокого уровня « ksIsStyleInDocument, ksDeleteStyleFromDocument - пример использования | Scroll |
| --- | --- |
  
LibStyle par; //структура параметров стиля кривой

strcpy(par.fileName, "с:\\\1.lcs") ;

par.styleNumber = 1;

par.typeAllocation = 1; //ссылка на библиотеку стилей

//проверяем, есть ли стиль в текущем документе

if (!ksIsStyleInDocument (CURVE_STYLE, &par, sizeof (par), 1)) {

Message ("Стиля в документе нет");

unsigned short tl = AddStyle (CURVE_STYLE, &par, sizeof (par), 1);

LineSeg (20, 20, 70, 20, tl);

CurveStyleParam par1;

int t = GetStyleParam (CURVE_STYLE, tl, &par1, sizeof (par1));

if (t) {

Message (par1.name);

//стиль уже должен быть

if (ksIsStyleInDocument (CURVE_STYLE, &par, sizeof (par), 1))

Message ("Стиль в документе есть");

//удалим стиль из документа

ksDeleteStyleFromDocument (CURVE_STYLE, &par, sizeof (par), 1);

}

else

Error ("ошибка");

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |