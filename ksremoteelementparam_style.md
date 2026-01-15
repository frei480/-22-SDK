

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Выносной элемент (Интерфейс ksRemoteElementParam) ](ksremoteelementparam.md) > [ksRemoteElementParam - свойства ](ksremoteelementparam_props.md) style - Стиль текста | Scroll [ [ [ ](ksremoteelementparam_width.md "К следующему разделу")](ksremoteelementparam_props.md "На уровень выше")](ksremoteelementparam_smooth.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksremoteelementparam.md)

Тип данных: long

Синтаксис Automation:

| style = iRemoteElementParam.style | Получить свойство ([* ](1.md)) |
| --- | --- |
| iRemoteElementParam.style = style | Установить свойство ([* ](1.md)) |
| style = iRemoteElementParam.GetStyle() | Получить свойство ([**](2.md)) |
| iRemoteElementParam.SetStyle( style ) | Установить свойство ([**](2.md)) |
  
Примечание:

Если style == INDICATIN_TEXT_LINE_ARR, создается динамический массив строк текста TEXT_LINE_ARR, структура которого описана в [StructTextLineParam](structtextlineparam.md). В противном случае создается динамический массив указателей на строки символов CHAR_STR_ARR.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |