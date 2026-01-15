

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Общие функции ](common_docum_fncts.md) CreateDocument - Создать документ (чертеж, фрагмент, текстовый документ, деталь, сборку) | Scroll [ [ [ ](createdocumentw.md "К следующему разделу")](common_docum_fncts.md "На уровень выше")](common_docum_fncts.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](create_open_close_save_document.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksCreateDocument](ksdocument2d_kscreatedocument.md).

Синтаксис:

reference LIB_FUNC CreateDocument (DocumentParam * par);

Выходной параметр:

| par | \- указатель на структуру параметров документа [DocumentParam](structdocumentparam.md). |
| --- | --- |
  
Возвращаемое значение:

| указатель на документ | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Документ может быть открыт как в видимом режиме, так и в невидимом (в этом случае документ не виден на экране, и все операции над ним скрыты от пользователя).

2\. Созданный документ автоматически становится текущим.

3\. Документ не будет создан в случае, если уже открыт документ с таким же именем.

4\. При использовании Unicode следует использовать функцию [CreateDocumentW](createdocumentw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |