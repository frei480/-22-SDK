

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Сервисные функции ](ag92071.md) ksOpenHelpFile - Открыть файл справки | Scroll [ [ [ ](kompasobject_kspumpwaitingmessages.md "К следующему разделу")](ag92071.md "На уровень выше")](kompasobject_ksisenabletaskaccess.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)..

Аналог данного метода при использовании API экспортных функций - [ksOpenHelpFile](ksopenhelpfile.md).

Синтаксис Automation:

BOOL ksOpenHelpFile (BSTR file, long command, long id);

Входные параметры:

| file | \- полное имя файла Справки, |
| --- | --- |
| command | \- тип Справки (контекстная, по команде и т.д.), |
| id | \- идентификатор страницы справки. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание :

1\. Синтаксис соответствует WinHelp.

2\. Функция открывает файл Справки КОМПАС.

3\. При закрытии системы окно Справки закроется автоматически.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |