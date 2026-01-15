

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с библиотеками ](ck1750127.md) > [Библиотека моделей (Интерфейсы ksModelLibrary и IModelLibrary ) ](ksmodellibrary.md) > [ksModelLibrary - методы ](ksmodellibrary_methods.md) ExistModelInLibrary - Проверить, существует ли в библиотеке указанная модель или папка | Scroll [ [ [ ](ksmodellibrary_modellibraryoperation.md "К следующему разделу")](ksmodellibrary_methods.md "На уровень выше")](ksmodellibrary_choicemodelfromlib.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmodellibrary.md)

Синтаксис Automation:

long ExistModelInLibrary (BSTR name);

Синтаксис COM:

long ExistModelInLibrary (LPOLESTR name);

Входной параметр:

| name | \- имя файла библиотеки моделей и модели (или папки) в нем. |
| --- | --- |
  
Возвращаемое значение:

| -1 | \- указанная библиотека не существует, |
| --- | --- |
| 0 | \- указанная модель или папка не существует, |
| 1 | \- модель или папка существует. |
  
Примечание:

Допускается задание имени файла библиотеки следующего вида: "c:\gr\lib1.l3d|детали|литье|фланец",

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