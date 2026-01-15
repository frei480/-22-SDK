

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс IInserts ](iinserts.md) > [IInserts - методы ](iinserts_methods.md) Add - Создать и добавить элемент в коллекцию | Scroll [ [ [ ](iinsertslibraries.md "К следующему разделу")](iinserts_methods.md "На уровень выше")](iinserts_methods.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](iinserts.md)

Синтаксис Automation:

IInsert* Add( BSTR Name, DocumentTypeEnum docType );

Синтаксис COM:

HRESULT Add ([in] BSTR Name,

DocumentTypeEnum docType,

[out, retval] IInsert** Result);

Входные параметры:

| Name | \- имя вставки в библиотеке. |
| --- | --- |
| docType ([DocumentTypeEnum](documenttypeenum.md)) | \- тип документа. Актуально для библиотек моделей (*.l3d). В эти библиотеки можно добавлять как сборки, так и модели. Если docType==ksDocumentPart, то это признак, что нужно добавить 3D модель. |
  
Возвращаемое значение:

| \- интерфейс [IInsert](iinsert.md) созданной вставки. |  |
| --- | --- |
  
Примечание:

Метод позволяет создать и добавить в библиотеку документ-вставку определенного типа. В библиотеки фрагментов можно вставлять фрагменты, в библиотеки моделей, как 3D модели, так и сборки. Имя вставки и названия папок в имени вставки отделяются символом "|".

Пример "детали|литье|фланец".

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |