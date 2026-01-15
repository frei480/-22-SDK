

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Функции вывода на печать ](print_docum_fncts.md) ksPrintKompasDocumentW - Напечатать КОМПАС-документ (Unicode) | Scroll [ [ [ ](ksprintkompasdocumentex.md "К следующему разделу")](print_docum_fncts.md "На уровень выше")](ksprintkompasdocument.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksPrintKompasDocument](kompasobject_ksprintkompasdocument.md).

Синтаксис:

int LIB_FUNC ksPrintKompasDocumentW( LPCWSTR fileName,

LPCWSTR toFile,

double scale);

Входные параметры:

| fileName | \- полное имя файла печатаемого документа, |
| --- | --- |
| toFile | \- имя файла, в который требуется выводить документ (*.prn и т.д.), или NULL, если нужно вывести сразу на принтер, |
| scale | \- масштаб вывода. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

При использовании ANSI следует использовать функцию [ksPrintKompasDocument](ksprintkompasdocument.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |