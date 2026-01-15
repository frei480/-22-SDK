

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) RemoveUniqueFile - Удалить уникальный служебный файл | Scroll [ [ [ ](removeuniquefilew.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](kssetrecovermode.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](uniquefilename_removeuniquefile_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksRemoveUniqueFile](kompasobject_ksremoveuniquefile.md).

Синтаксис:

void RemoveUniqueFile (char *nameFile);

Описание:

Удалить служебный файл с уникальным именем, предварительно полученным с помощью функции [UniqueFileName](uniquefilename.md).

Возвращаемое значение:

| 1 | \- в случае успешного выполнения, |
| --- | --- |
| 0 | \- в случае ошибки. |
  
Примечание.

При использовании Unicode следует использовать функцию [RemoveUniqueFileW](removeuniquefilew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |