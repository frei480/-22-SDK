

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Размеры и технологические обозначения ](cm1742473.md) > [Функции построения размеров /обозначений ](dims_signs_fncts_common.md) ksMoveQualityIteratorW - Двигаться по квалитетам (Unicode) | Scroll [ [ [ ](ksordinateddimension.md "К следующему разделу")](dims_signs_fncts_common.md "На уровень выше")](ksmovequalityiterator.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksIterator::ksMoveQualityIterator](ksiterator_ksmovequalityiterator.md).

Синтаксис:

int LIB_FUNC ksMoveQualityIteratorW (reference iterator,

QualityContensParamW* param,

unsigned char inMM,

unsigned char ch);

Входные параметры:

| inMM | \- размерность параметров minLimit, maxLimit, high, low : 1 - миллиметры, 0 - единицы измерения текущего документа. |
| --- | --- |
| ch | \- направление перемещения итератора: F - первый квалитет, N - следующий квалитет. |
  
Выходные параметры:

| param | \- указатель на структуру параметров квалитета [StructQualityContensParam](structqualitycontensparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |