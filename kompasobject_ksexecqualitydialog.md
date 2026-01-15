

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksExecQualityDialog - Вызов диалога Выбор квалитета | Scroll [ [ [ ](kompasobject_ksgetapplication7.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksexecutelibrarycommand.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksExecQualityDialog](ksexecqualitydialog.md).

Синтаксис Automation:

BOOL ksExecQualityDialog( long HWindow, BSTR curQual, double * dimValue, long inMM, LPDISPATCH param );

Входные параметры:

| HWindow | \- дескриптор окна, |
| --- | --- |
| curQual | \- текущее значение квалитета, |
| dimValue | \- значение для которого требуется выбрать квалитет или NULL, |
| inMM | \- размерность параметров dimValue, high, low : 1 - миллиметры, 0 - единицы измерения текущего документа. |
  
Выходной параметр:

| param | \- указатель на интерфейс структуры параметров квалитета [ksQualityContensParam](ksqualitycontensparam.md). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае выбора квалитета, |
| --- | --- |
| FALSE | \- отмены выбора или ошибки. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |