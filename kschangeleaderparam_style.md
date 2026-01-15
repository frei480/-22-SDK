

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Знак изменения (Интерфейс ksChangeLeaderParam) ](kschangeleaderparam.md) > [ksChangeLeaderParam - свойства ](kschangeleaderparam_props.md) style - Стиль текста | Scroll [ [ [ ](kschangeleaderparam_x.md "К следующему разделу")](kschangeleaderparam_props.md "На уровень выше")](kschangeleaderparam_signtype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kschangeleaderparam.md)

Тип данных: long

Значения свойства:

| номер системного стиля, |  |
| --- | --- |
| номер пользовательского стиля. |  |
| INDICATIN_TEXT_LINE_ARR | \- в этом случае текст задается массивом строк, и стиль текста может быть указан индивидуально для каждой строки. |
  
[Системные стили текстов...](tstyles.md)

Синтаксис Automation:

| style = iChangeLeaderParam.style | Получить свойство ([* ](1.md)) |
| --- | --- |
| iChangeLeaderParam.style = style | Установить свойство ([* ](1.md)) |
| style = iChangeLeaderParam.GetStyle() | Получить свойство ([**](2.md)) |
| iChangeLeaderParam.SetStyle( style ) | Установить свойство ([**](2.md)) |
  
Примечание:

Если style = INDICATIN_TEXT_LINE_ARR, то динамический массив pText - типа TEXT_LINE_ARR. В остальных случаях - типа CHAR_STR_ARR.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |