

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Итератор (Интерфейс ksIterator) ](ksiterator.md) > [ksIterator - методы ](ksiterator_methods.md) ksMoveQualityIterator - Перемещаться по квалитетам | Scroll [ [ [ ](ksltvariant.md "К следующему разделу")](ksiterator_methods.md "На уровень выше")](ksiterator_ksmoveiterator.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksiterator.md)

Аналог данного метода при использовании API экспортных функций - [ksMoveQualityIterator](ksmovequalityiterator.md).

Синтаксис Automation:

BOOL ksMoveQualityIterator (LPDISPATCH param,

short inMM,

BSTR ch);

Входные параметры:

| param | \- указатель на интерфейс параметров квалитета [ksQualityContensParam](ksqualitycontensparam.md), |
| --- | --- |
| inMM | \- размерность параметров интервала квалитета minLimit, maxLimit, high, low : 1 - миллиметры, 0 - единицы измерения текущего документа. |
| ch | \- направление перемещения итератора: F - предыдущий квалитет, N - следующий квалитет. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |