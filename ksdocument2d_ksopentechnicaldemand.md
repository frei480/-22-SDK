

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Оформление чертежа ](bt1730281.md) ksOpenTechnicalDemand - Открыть технические требования | Scroll [ [ [ ](ksdocument2d_ksopenview.md "К следующему разделу")](bt1730281.md "На уровень выше")](ksdocument2d_ksopendocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [OpenTechnicalDemand](opentechnicaldemand.md).

Синтаксис Automation:

long ksOpenTechnicalDemand (LPDISPATCH pGab,

long style);

Входные параметры:

| pGab | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) параметров листов технических требований типа RECT_ARR, |
| --- | --- |
| style | \- стиль текста для технических требований. |
  
[Системные стили текстов...](tstyles.md)

Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Технические требования - составной объект оформления чертежа. Объекты [ksDocument2D::ksTextLine](ksdocument2d_kstextline.md), вводимые между ksOpenTechnicalDemand и [ksDocument2D::ksCloseTechnicalDemand](ksdocument2d_ksclosetechnicaldemand.md), принадлежат техническим требованиям.

2\. Технические требования могут состоять из нескольких строк, строки могут состоять из нескольких компонент. Компоненты могут изменять параметры текущего шрифта.

ksCloseTechnicalDemand возвращает указатель на технические требования.

Если style = 0, то стиль текста - умолчательный.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |