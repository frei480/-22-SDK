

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


| [API экспортных функций](export_function.md) > [Функции работы с текстовым документом ](cn1724036.md) CreateTextDocumentW - Создать текстовый документ (Unicode) | Scroll [ [ [ ](ksgettxtdocumentpagescount.md "К следующему разделу")](cn1724036.md "На уровень выше")](createtextdocument.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocumentTxt::ksCreateDocument](ksdocumenttxt_kscreatedocument.md).

Синтаксис:

reference LIB_FUNC CreateTextDocumentW (TextDocumentParamW * par);

Входные параметры:

| par | [\- указатель на структуру параметров ](structtextdocumentparam.md)[TextDocumentParam](structtextdocumentparam.md). |
| --- | --- |
  
Возвращаемое значение:

| указатель на документ | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Документ становится текущим (видимым или невидимым).

2\. Задается полное имя файла.

3\. При использовании ANSI следует использовать функцию [CreateTextDocument](createtextdocument.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |