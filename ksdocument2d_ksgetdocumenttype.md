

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Работа с документом ](bt1730260.md) ksGetDocumentType - Получить тип документа | Scroll [ [ [ ](ksdocument2d_ksrebuilddocument.md "К следующему разделу")](bt1730260.md "На уровень выше")](bt1730260.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksGetDocumentType](ksgetdocumenttype.md).

Синтаксис Automation:

long ksGetDocumentType (long doc);

Входные параметры:

| doc | \- указатель на документ, |
| --- | --- |
  
Возвращаемое значение:

| тип документа | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
[Типы документов](doctype.md)

Примечание:

Если указатель doc = 0, возвращается тип активного документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |