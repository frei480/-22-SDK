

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Размеры и технологические обозначения ](cm1742473.md) > [Функции построения размеров /обозначений ](dims_signs_fncts_common.md) ksExecQualityDialogW - Вызов диалога Выбор квалитета (Unicode) | Scroll [ [ [ ](ksgetleadershelflength.md "К следующему разделу")](dims_signs_fncts_common.md "На уровень выше")](ksexecqualitydialog.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksExecQualityDialog ](kompasobject_ksexecqualitydialog.md).

Синтаксис:

int LIB_FUNC ksExecQualityDialogW( void *HWindow, LPWSTR curQual, double * dimValue,

short inMM, QualityContensParamW * param );

Входные параметры:

| HWindow | \- дескриптор окна, |
| --- | --- |
| curQual | \- текущее значение квалитета, |
| dimValue | \- значение, для которого требуется выбрать квалитет или NULL, |
| inMM | \- размерность параметров dimValue, high, low : 1 - миллиметры, 0 - единицы измерения текущего документа. |
  
Выходной параметр:

| param | \- указатель на структуру параметров квалитета [QualityContensParamW](structqualitycontensparamw.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае выбора квалитета, |
| --- | --- |
| 0 | \- в случае отмены выбора или ошибки. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |