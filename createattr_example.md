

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


| » Нет разделов более высокого уровня « CreateAttr - Пример использования | Scroll |
| --- | --- |
  
void CreateAttr_Example (void) {

// создадим атрибут для типа атрибута с колонками

// DOUBLE_ATTR_TYPE, STRING_ATTR_TYPE, LINT_ATTR_TYPE

// Предполагается, что данный тип уже существует

ksAttribute attrPar;

//структура данных для оформления атрибута

struct {

double a;

char c[MAX_TEXT_LENGTH];

long b;

} bufS;

// заполним поля атрибута

bufS.a = 987654321.0;

bufS.b = 99999l;

strcpy(bufS.c,"Исполнение 1");

//заполним параметры структуры атрибута

strcpy(attrPar.comment,"элемент"); //комментарий атрибута

attrPar.key1 = 1; // рекоменд. как код разработчика

attrPar.key2 = 10; // рекоменд. как код атрибута

attrPar.key3 = 100; // рекоменд. как код разработчика

attrPar.key4 = 0; // системный код атрибута

// значения от 0 до 1000 зарезервированы АСКОН

attrPar.flagVisible = 0; //массив, определяющий для каждой колонки

// атрибут видимость-невидимость

// 0 -видимое поле 1- невидимое поле

attrPar.values = &bufS; // массив значений ячеек таблицы атрибутов

// сначала все значения для 1-ой строки,

// затем все значения для 2-ой строки и т.д.

attrPar.valSize = sizeof(bufS);

strcpy(attrPar.password,"111"); //пароль

double x, y;

reference pObj;

RequestInfo info;

memset(&info, 0, sizeof(info));

info.prompt = " Укажите объект ";

int j = Cursor(&info, &x ,&y, 0, 0);

if (j) {

if(ExistObj(pObj = FindObj(x, y, MAXDOUBLE))){

LightObj(pObj, 1);

//запросить имя библиотеки

char nameFile[128];

if(!ChoiceFile("*.tip",NULL, nameFile, 128))

nameFile[0]='\0'; //будем искать в документе

double numb;

j = ReadDouble("Ввести номер типа атрибута", 1000.,0, 1e12,&numb);

if(j) {

reference attr= ksCreateAttr(pObj, &attrPar, numb, nameFile);

if (!attr) MessageBoxResult(); // неудачное завершение

}

LightObj(pObj, 0);

}

}

}; /* CreateAttr */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |