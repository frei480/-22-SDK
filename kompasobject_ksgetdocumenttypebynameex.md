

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksGetDocumentTypeByNameEx - Получить тип и специализацию документа по имени файла | Scroll [ [ [ ](kompasobject_ksgetdocumenttypebyname.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksgetdocumenttype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Синтаксис Automation:

BSTR ksGetDocumentTypeByNameEx( BSTR fileName, long * docType, long * errorId );

Входные параметры:

| fileName | \- полное имя файла документа. |
| --- | --- |
  
Выходные параметры:

| docType | \- тип документа DocType "ldefin2d.h", |
| --- | --- |
| errorId | \- номер ошибки, если не удалось получить тип документа. |
  
Возвращаемое значение:

|  | Специализация документа. |
| --- | --- |
  
Примечание:

Возможные ошибки получения типа документа:

•etError64 64 - Документ не найден или неверная структура файла,

•etError217 217 - Документ создан более поздней версией,

•etError218 218 - Файл защищен с помощью приложения КОМПАС-Защита.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |