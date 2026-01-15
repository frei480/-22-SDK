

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


| » Нет разделов более высокого уровня « CreateSpcIterator, ksGetSpcObjectColumnText, ksSetSpcObjectColumnText - пример использования | Scroll |
| --- | --- |
  
reference spcObj = 0;

double numbObj; //уникальный номер объекта

//создадим объект спецификации

if( ::ksSpcObjectCreate("graphic.lyt", //имя библиотеки типов

1, // номер типа спецификации

20, 0, //номер раздела и подраздела

0, //тип атрибута

0)) { //базовый объект

spcObj = ::ksSpcObjectEnd();

//запомним номер объекта

numbObj = ::ksGetSpcObjectNumber ( spcObj);

}

//создадим итератор для навигации по объектам спецификации

reference iter = ::CreateSpcIterator("graphic.lyt", 1, 0);

if (!iter)

::MessageBoxResult(); // неудачное завершение - выдадим результат работы нашей функции

else {

reference spcObj;

char buf[120];

// найдем первый объект

spcObj = ::MoveIterator(iter, 'F');

if (spcObj && ::ExistObj(spcObj)) {

//у всех объектов в обозначении добавим "-01"

//а у объекта с номером numbObj - "-02"

do {

//возьмем текст обозначения

::ksGetSpcObjectColumnText (spcObj

SPC_CLM_MARK, //тип колонки SPC_CLM_FORMAT...SPC_CLM_USER

1, //номер колонки данного типа начиная с 1

buf, 120); //указатель

double n = ::ksGetSpcObjectNumber (spcObj);

//добавим к обозначению нужную добавку

strcat(buf, n == numbObj ? "-02" : "-01");

//откроем объект на редактирование

::ksSpcObjectEdit(spcObj);

//в этом блоке можно редактировать все колонки спецификации,

//подключать или отключать ассоциированную геометрию

//в нашем случае заменим обозначение

::kSetSpcObjectColumnText (SPC_CLM_MARK, //тип колонки SPC_CLM_FORMAT...SPC_CLM_USER

1, //номер колонки данного типа начиная с 1

buf); //указатель

//закроем объет после редактирования

::ksSpcObjectEnd();

//найдем следующий объект

spcObj = ::MoveIterator(iter, 'N');

} while(spcObj && ::ExistObj(spcObj));

}

//удалим итератор

::DeleteIterator(iter);

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |