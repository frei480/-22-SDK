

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Общие функции ](common_docum_fncts.md) ksSheetSetupDlg - Открыть диалог для задания формата листа | Scroll [ [ [ ](kssheetsetupdlgw.md "К следующему разделу")](common_docum_fncts.md "На уровень выше")](ksdistancecurvecurve.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kssheetsetupdlg_example.md)

Синтаксис:

int ksSheetSetupDlg (DocumentParam* docPar, void *HWindow);

Входные параметры:

| docPar | [\- указатель на ](structdocumentparam.md)[структуру параметров документа](structdocumentparam.md), |
| --- | --- |
| Hwindow | \- дескриптор окна. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- при выходе из диалога по отмене. |
  
Примечание:

1\. Параметры docPar могут быть только параметрами чертежа, для любого другого типа документа функция ничего не сделает. Перед использованием функции необходимо правильно проинициализировать структуру docPar.

2\. При использовании Unicode следует использовать функцию [ksSheetSetupDlgW](kssheetsetupdlgw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |