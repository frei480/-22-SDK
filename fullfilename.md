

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


| [API экспортных функций](export_function.md) > [Функции работы с файлами документов ](work_with_files_common.md) FullFileName - Получить полное имя файла | Scroll [ [ [ ](fullfilenamew.md "К следующему разделу")](work_with_files_common.md "На уровень выше")](choicefile.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](fullfilename_getrightfilename_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksFullFileName](kompasobject_ksfullfilename.md).

Синтаксис:

unsigned int LIB_FUNC FullFileName (LPSTR oldName, LPSTR newName, unsigned int sizeBuf);

Входные параметры:

| oldName | \- буфер для имени файла, |
| --- | --- |
| sizeBuf | \- размер буфера для имени файла. |
  
Выходные параметры:

| newName | \- буфер для полного имени файла. |
| --- | --- |
  
Возвращаемое значение:

| длина имени файла | \- в случае удачного завершения, |
| --- | --- |
| NULL | \- в случае отказа от выбора. |
  
Примечание:

1\. Если sizeBuf меньше требуемой длины - newName не формируется.

2\. При использовании Unicode следует использовать функцию [FullFileNameW](fullfilenamew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |