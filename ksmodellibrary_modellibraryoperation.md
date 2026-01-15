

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с библиотеками ](ck1750127.md) > [Библиотека моделей (Интерфейсы ksModelLibrary и IModelLibrary ) ](ksmodellibrary.md) > [ksModelLibrary - методы ](ksmodellibrary_methods.md) ModelLibraryOperation - Действия с библиотекой моделей | Scroll [ [ [ ](ksfragmentlibrary.md "К следующему разделу")](ksmodellibrary_methods.md "На уровень выше")](ksmodellibrary_existmodelinlibrary.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](ksmodellibrary.md)

Синтаксис Automation:

long ModelLibraryOperation (BSTR libName,

long type);

Синтаксис COM:

long ModelLibraryOperation (LPOLESTR libName,

long type);

Входные параметры:

| libName | \- имя файла библиотеки моделей, |
| --- | --- |
| type | \- тип действия. |
  
[Типы действий с библиотекой моделей...](endtype.md)

Возвращаемое значение:

| 1 | \- в случае успешного завершения. |
| --- | --- |
  
Примечания:

1\. При выполнении операций -1, 0, 1, 4, 5 libName - полное имя файла библиотеки моделей.

2\. При выполнении операций 2, 3 libName - полное имя файла библиотеки моделей путь внутри библиотеки с именем редактируемой модели.

3\. Допускается задание имени файла библиотеки следующего вида: "c:\gr\lib1.l3d|детали|литье|фланец",

где

c:\gr\lib1.l3d - имя файла библиотеки моделей,

|детали|литье| - разделы, подразделы внутри библиотеки моделей,

фланец - имя модели.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |