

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


| [API интерфейсов. Версия 5](ag57940.md) > [База данных (Интерфейс ksDataBaseObject) ](ksdatabaseobject.md) > [ksDataBaseObject - методы ](ksdatabaseobject_methods.md) ksReadStrFrFile - Считать строку из текстового файла запросов | Scroll [ [ [ ](ksdatabaseobject_ksrelation.md "К следующему разделу")](ksdatabaseobject_methods.md "На уровень выше")](ksdatabaseobject_ksreadrecord.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdatabaseobject.md)

Аналог данного метода при использовании API экспортных функций - [ReadStrFromTextFile](readstrfromtextfile.md).

Синтаксис Automation:

BSTR ksReadStrFrFile (long f,

long* res,

long numb);

Входные параметры:

| f | \- указатель на текстовый файл, |
| --- | --- |
| numb | \- номер строки. |
  
Выходной параметр:

| res | \- результат работы метода: 1 - в случае успешного завершения, 0 - в случае неудачи. |
| --- | --- |
  
Возвращаемое значение:

|  | \- строка обращения к базе данных. |
| --- | --- |
  
Примечание:

Строка обращения к базе данных начинается с номера, далее после двоеточия идет текст обращения, например:

3:select d,f from Table1 where d=10 and f>d

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |