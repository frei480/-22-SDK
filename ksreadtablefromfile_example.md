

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


| » Нет разделов более высокого уровня « ksReadTableFromFile - Пример использования | Scroll |
| --- | --- |
  
char tabName[250];

int j1;

do {

//выберем файл таблицы

if((j1 = ksChoiceFile("*.tbl","таблицы(*.tbl)|*.tbl|Все файлы (*.*)|*.*|", tabName, 250, 0)) != 0){

double x, y;

//подготовим структуры фантома и запросов для Placement

struct Phantom rub;

rub.type1.xBase = 0;

rub.type1.yBase = 0;

rub.type1.scale = 1;

rub.phType = 1;

//во временную группу положим вставку фрагмента, взятую из библиотеки фрагментов

PlacementParam par;

par.xBase = 0;

par.yBase = 0;

par.ang = 0;

par.scale = 1 ;

//создаем временную группу

rub.type1.gr = NewGroup (1);

reference pTab = ksReadTableFromFile(tabName); //полное имя к файлу таблицы

EndGroup();

if (pTab && Cursor(NULL, &x, &y, &rub)) {

//сдвигаем группу

MoveObj(rub.type1.gr, x, y);

//ставим группу в модель

StoreTmpGroup(rub.type1.gr);

ClearGroup(rub.type1.gr);

DeleteObj(rub.type1.gr);

}

else {

if (pTab)

Error("Ошибка при считывании таблицы");

DeleteObj(rub.type1.gr);

}

}

} while(j1);

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |