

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


| [API экспортных функций](export_function.md) > [Функции работы с текстовым документом ](cn1724036.md) ksGetTxtDocumentPagesCount - Получить количество листов текстового документа | Scroll [ [ [ ](work_with_files_common.md "К следующему разделу")](cn1724036.md "На уровень выше")](createtextdocumentw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocumentTxt::GetTxtDocumentPagesCount](ksdocumenttxt_gettxtdocumentpagescount.md).

Синтаксис:

int ksGetTxtDocumentPagesCount (reference txtDoc);

Входные параметры:

| txtDoc | \- указатель на текстовый документ. |
| --- | --- |
  
Возвращаемое значение:

| количество листов | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если txtDoc=0 - возвращается количество листов текущего текстового документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |