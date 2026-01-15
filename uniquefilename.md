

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) UniqueFileName - Получить уникальное имя файла | Scroll [ [ [ ](uniquefilenamew.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](removeuniquefilew.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](uniquefilename_removeuniquefile_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksUniqueFileName](kompasobject_ksuniquefilename.md).

Синтаксис:

unsigned int UniqueFileName (char *buff, unsigned int sizeBuf);

Входные параметры:

| buff | \- буфер для имени файла, |
| --- | --- |
| sizeBuf | \- размер буфера для имени файла. |
  
Возвращаемое значение:

| длина имени файла | \- в случае удачного завершения, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание:

1\. Получить уникальное имя для создания служебного файла в процессе работы библиотеки и поместить его в буфер buff. Параметр sizeBuf определяет размер буфера. Имя регистрируется и запоминается системой. По окончании работы в случае, если файл с таким именем существует, он будет автоматически удален.

2\. При использовании Unicode следует использовать функцию [UniqueFileNameW](uniquefilenamew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |