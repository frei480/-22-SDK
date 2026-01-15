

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Основная надпись (Интерфейс ksStamp) ](ksstamp.md) > [ksStamp - методы ](ksstamp_methods.md) ksTextLine - Задать компоненту строки текста или строку текста полностью | Scroll [ [ [ ](ksobject2dnotifyresult.md "К следующему разделу")](ksstamp_methods.md "На уровень выше")](ksstamp_kssettextlinealign.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksstamp.md)

Аналог данного метода при использовании API экспортных функций - [TextLine](textline.md).

Синтаксис Automation:

ksTextLine(LPDISPATCH textItem);

Входной параметр:

| textItem | \- указатель на интерфейс [ksTextItemParam](kstextitemparam.md) для компоненты текста или указатель на интерфейс [ksTextLineParam](kstextlineparam.md) для всей строки. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Данная функция предназначена для задания сложно-структурированного текста, отдельные компоненты которого имеют различные параметры.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |