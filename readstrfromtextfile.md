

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с базами данных ](db_obj_fncts_common.md) ReadStrFromTextFile - Считать строку из текстового файла запросов | Scroll [ [ [ ](readstrfromtextfilew.md "К следующему разделу")](db_obj_fncts_common.md "На уровень выше")](readrecord.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](opentextfile_closetextfile_readstrfromtextfile_example.md)

Аналог данной функции при использовании Automation - метод [ksDataBaseObject::ksReadStrFrFile](ksdatabaseobject_ksreadstrfrfile.md).

Синтаксис:

int ReadStrFromTextFile (reference f, char * buff, int numb);

Входные параметры:

| f | \- указатель на текстовый файл, |
| --- | --- |
| numb | \- номер строки. |
  
Выходной параметр:

| buff | \- результат работы метода. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Строка обращения к базе данных начинается с номера, далее после двоеточия идет текст обращения, например:

3:select d,f from Table1 where d=10 and f>d

2\. При использовании Unicode следует использовать функцию [ReadStrFromTextFileW](readstrfromtextfilew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |