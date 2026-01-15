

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) GetRightFileName - Получить действительное имя файла | Scroll [ [ [ ](getrightfilenamew.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](fullfilenamew.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](fullfilename_getrightfilename_example.md)

Синтаксис:

unsigned int GetRightFileName (char *fileName, unsigned int sizeBuf);

Входные параметры:

| fileName | \- буфер для имени файла, |
| --- | --- |
| sizeBuf | \- размер буфера для имени файла. |
  
Возвращаемое значение:

| длина имени файла | \- в случае удачного завершения, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание.

При использовании Unicode следует использовать функцию [GetRightFileNameW](getrightfilenamew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |