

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с библиотеками ](ck1750127.md) > [Библиотека моделей (Интерфейсы ksModelLibrary и IModelLibrary ) ](ksmodellibrary.md) > [ksModelLibrary - методы ](ksmodellibrary_methods.md) AddD3DocumentToLibrary - Добавить модель с указанным именем файла в указанную библиотеку моделей | Scroll [ [ [ ](ksmodellibrary_checkmodellibrary.md "К следующему разделу")](ksmodellibrary_methods.md "На уровень выше")](ksmodellibrary_methods.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](ksmodellibrary.md)

Синтаксис Automation:

long AddD3DocumentToLibrary (BSTR libName,

BSTR libFile);

Синтаксис COM:

long AddD3DocumentToLibrary (LPOLESTR libName,

LPOLESTR fileName);

Входные параметры:

| libName | \- имя файла библиотеки моделей, |
| --- | --- |
| libFile | \- имя файла модели. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения. |
| --- | --- |
  
Примечание:

Имя файла библиотеки моделей должно содержать путь внутри библиотеки и имя модели, например: "c:\gr\lib1.l3d|детали|литье|фланец",

где

c:\gr\lib1.l3d - имя файла библиотеки моделей,

|детали|литье| - разделы, подразделы внутри библиотеки фрагментов,

фланец - имя модели.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |