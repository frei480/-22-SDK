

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Функции вывода на печать ](print_docum_fncts.md) ksPrintKompasDocumentExW - Напечатать КОМПАС-документ (Unicode) | Scroll [ [ [ ](doc_tunes_fncts.md "К следующему разделу")](print_docum_fncts.md "На уровень выше")](ksprintkompasdocumentex.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksPrintKompasDocumentEx](kompasobject_ksprintkompasdocumentex.md).

Синтаксис:

int ksPrintKompasDocumentEx( LPCWSTR fileName,

LPCWSTR toFile,

double scale,

int fKompasPrinter );

Входные параметры:

| fileName | \- полное имя файла печатаемого документа, |
| --- | --- |
| toFile | \- имя файла, в который требуется выводить документ (*.prn и т.д.), или NULL, если нужно вывести сразу на принтер, |
| Scale | \- масштаб вывода, |
| fKompasPrint | \- TRUE - используем принтер Компас, \- FALSE - умолчательный принтер Windows. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

1\. При использовании ANSI следует использовать функцию [ksPrintKompasDocumentEx](ksprintkompasdocumentex.md).

2\. Функция является развитием [ksPrintKompasDocumentW](ksprintkompasdocumentw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |