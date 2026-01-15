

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс ITextItem ](itextitem.md) > [ITextItem - свойства ](itextitem_props.md) SizeFactor - Размерный коэффициент текста для дроби, отклонений, выражения типа суммы | Scroll [ [ [ ](itextitem_str.md "К следующему разделу")](itextitem_props.md "На уровень выше")](itextitem_number.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextitem.md)

Тип данных: из перечисления [ksTextSizeEnum](kstextsizeenum.md)

Синтаксис Automation:

| SizeFactor = iObject.SizeFactor | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.SizeFactor = SizeFactor | Установить свойство ([* ](1.md)) |
| SizeFactor = iObject.GetSizeFactor() | Получить свойство ([**](2.md)) |
| iObject.SetSizeFactor(SizeFactor) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_SizeFactor(&SizeFactor) | Получить свойство |
| --- | --- |
| iObject->put_SizeFactor(SizeFactor) | Установить свойство |
  
Примечание:

1\. Свойство позволяет установить и получить размерный коэффициент текста для дроби, отклонений, выражения типа суммы.

2\. Это свойство используется для компонент типа ksTItNumerator, ksTItDenominator, ksTItSBase из перечисления [ksTextItemEnum](kstextitemenum.md).

3\. Размерный коэффициент текста используется для задания размера текста дроби, отклонений, для выражения типа суммы

Для дроби и отклонений используются:

| ksTextNormal | \- полной высоты, |
| --- | --- |
| ksTextMiddle | \- в 1.5 раза меньше, |
| ksTextSmall | \- в 2 раза меньше. |
  
Для выражения типа суммы используются:

| ksTextNormal | \- нормальной высоты, |
| --- | --- |
| ksTextBig | \- в 1.5 раза больше. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |