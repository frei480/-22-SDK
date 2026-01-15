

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ спецификация (Интерфейс ksSpcDocument) ](ksspcdocument.md) > [ksSpcDocument - методы ](ck1881939.md) ksSaveDocumentEx - Сохранить документ с новым именем файла | Scroll [ [ [ ](ksspcdocument_kssavetodxf.md "К следующему разделу")](ck1881939.md "На уровень выше")](ksspcdocument_kssavedocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspcdocument.md)

Синтаксис Automation:

BOOL ksSaveDocumentEx( BSTR FileName, long SaveMode );

Синтаксис COM:

BOOL ksSaveDocumentEx( LPOLESTR FileName, long SaveMode );

Входные параметры:

| FileName | \- новое имя файла документа, |
| --- | --- |
| SaveMode | \- версия для сохранения: -1 - в предыдущую версию, 0 - в текущую версию, 1 - в версию 5.11. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Если FileName = NULL, то используется имя файла из документа. Если же и в документе отсутствует имя файла, то взводится ошибка.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |