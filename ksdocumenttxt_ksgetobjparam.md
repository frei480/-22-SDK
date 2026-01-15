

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


| [API интерфейсов. Версия 5](ag57940.md) > [Текстовый документ (Интерфейс ksDocumentTxt) ](ksdocumenttxt.md) > [ksDocumentTxt - методы ](ksdocumenttxt_methods.md) ksGetObjParam - Получить параметры объекта | Scroll [ [ [ ](ksdocumenttxt_ksopendocument.md "К следующему разделу")](ksdocumenttxt_methods.md "На уровень выше")](ksdocumenttxt_ksgetdocumentpagescount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocumenttxt.md)

Аналог данного метода при использовании API экспортных функций - [GetObjParam](getobjparam.md).

Синтаксис Automation:

long ksGetObjParam (long reference, LPDISPATCH param, long paramType);

Входные параметры:

| reference | \- указатель на объект, |
| --- | --- |
| paramType | \- тип параметров объекта. |
  
Выходные параметры:

| param | \- указатель на интерфейс параметров. |
| --- | --- |
  
[Типы объектов и интерфейсы...](objtypes.md)

Возвращаемое значение:

| тип объекта | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

1\. Параметр paramType может принимать значения ALLPARAM, SHEET_ALLPARAM, DOCUMENT_STATE.

2\. Возвращаемым значением может быть TXT_DOCUMENT_OBJ.

3\. Перед применением метода указатель param должен быть задан, например, с помощью метода[ KompasObject::GetParamStruct](kompasobject_getparamstruct.md).

4\. Вызов метода с нулевыми значениями параметров param и parType позволяет получить тип объекта по его reference.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |