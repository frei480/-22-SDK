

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) ChoiceFile - Показать диалог и выбрать в нем имя файла для чтения | Scroll [ [ [ ](fullfilename.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](work_with_files_common.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](createattrtype_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksChoiceFile](kompasobject_kschoicefile.md).

Синтаксис:

unsigned int ChoiceFile (char *ext, char *filtr, char *name, unsigned int sizeBuf);

Входные параметры:

| ext | \- расширение имени файла, |
| --- | --- |
| filtr | \- фильтр поиска (0 - формируется автоматически), |
| sizeBuf | \- размер буфера для имени файла. |
  
Выходные параметры:

| name | \- буфер для имени файла. |
| --- | --- |
  
Возвращаемое значение:

| длина имени файла | \- в случае удачного завершения, |
| --- | --- |
| NULL | \- в случае отказа от выбора. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |